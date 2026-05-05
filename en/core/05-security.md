# 05. Security

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects.

## Purpose

The minimum security posture every backend project follows. This is not an exhaustive security audit — it's the floor below which a service is considered broken.

If a beginner reads only one document in this repo, this is the one that prevents the worst incidents.

## The standard

### Secrets

`[RIGID]` Secrets never live in code. Not in source, not in config files, not in Docker images. They live only in:
- Environment variables loaded at boot.
- A managed secret store (Vault, AWS Secrets Manager, Doppler, etc.).
- An encrypted file decrypted at deploy time.

`[RIGID]` Every project ships a `.env.example` with **placeholder values** for every required variable. The real `.env` is gitignored.

`[RIGID]` Boot validation: the app crashes loudly at startup if any required secret is missing. No `undefined` propagating into a connection string.

`[RIGID]` Files matching `*secret*`, `*credentials*`, `.env`, `.env.*` (except `.env.example`) are in `.gitignore`. Verify with `git check-ignore .env`.

### Authentication tokens

`[RIGID]` JWTs (or any session token) carry the **minimum claims** needed to authorize. Don't pack the full user object — fetch fresh data per request.

`[RIGID]` Token expiration is bounded. Defaults:
- Access token: 1–48 hours.
- Refresh token: 7–30 days.
- Service-to-service (long-lived): 90 days max, with rotation.

`[RIGID]` Token storage in browsers: **HttpOnly cookies**, not `localStorage`. `localStorage` is readable by any compromised dependency or browser extension; HttpOnly cookies are not. The trade-off is CSRF, which is solvable; XSS-stolen tokens are not.

```js
res.cookie('session', token, {
    httpOnly: true,
    secure: true,                  // requires HTTPS
    sameSite: 'lax',               // 'strict' if no third-party iframes
    maxAge: 48 * 60 * 60 * 1000,
});
```

CSRF protection becomes mandatory because cookies auto-send. Pick one:
- **Double-submit cookie**: server sets a non-HttpOnly `csrf_token` cookie at login; SPA echoes it in `X-CSRF-Token` on mutations; server compares.
- **SameSite=Strict + Origin check on mutations**: simpler, slightly weaker.

`[CONTEXTUAL]` Mobile/native clients without cookie storage may use `Authorization: Bearer`. Document the channel separation.

### JWT secret rotation

`[RIGID]` Two active signing secrets at all times: `JWT_SECRET_PRIMARY` and `JWT_SECRET_PREVIOUS`. Sign with primary; verify against either. On rotation:
1. Generate new secret.
2. Move current primary → previous.
3. Set new as primary.

Tokens signed before rotation continue to verify against `previous` until they expire (max ~48h). Rotate quarterly or on suspicion of leak. Add a `kid` (key id) header to JWTs so the verifier picks the right secret.

`[RIGID]` Every project documents its rotation procedure in `docs/security.md` and tests it at least once per year.

### Logging and PII

`[RIGID]` The logger has a redaction list. Sensitive fields are replaced with `[REDACTED]` before they reach disk or any log shipper.

```js
// core/logger.js
const REDACT_PATHS = [
    'req.body.password',
    'req.body.current',
    'req.body.new',
    'req.body.token',
    'req.body.api_key',
    'req.body.secret',
    'req.headers.authorization',
    'req.headers.cookie',
    '*.password',
    '*.token',
    '*.secret',
    '*.api_key',
    '*.jwt',
];

const logger = pino({ redact: { paths: REDACT_PATHS, censor: '[REDACTED]' } });
```

`[RIGID]` Adding a new sensitive field to a model triggers a logger update **in the same PR**. Reviewer should reject otherwise.

`[GUIDELINE]` Avoid logging full request bodies in production. Log the request-id, method, path, status, latency. If you need the body for debugging, log it temporarily behind a feature flag and remove it.

### Input validation

`[RIGID]` Every endpoint validates input at the boundary using a schema (`Joi`, `Zod`, etc.) defined in `data/schemas/`. Routes never trust `req.body` directly.

```js
router.post('/', async (req, res, next) => {
    const { error, value } = schemas.cow.create.validate(req.body);
    if (error) return res.status(400).json({ error: 'Invalid input', fields: error.details });
    try {
        const cow = await manager.create(value);
        res.status(201).json(cow);
    } catch (err) { next(err); }
});
```

`[RIGID]` SQL injection is prevented by **always** using the ORM's parameterized queries. Never concatenate user input into a SQL string.

```js
// Bad — DON'T
const cows = await sequelize.query(`SELECT * FROM cows WHERE name = '${req.query.q}'`);

// Good
const cows = await sequelize.query(
    'SELECT * FROM cows WHERE name = :q',
    { replacements: { q: req.query.q } }
);
```

### Trust proxy

`[RIGID]` Behind a reverse proxy (nginx, Cloudflare, AWS ALB), `app.set('trust proxy', N)` matches the deployment topology. The number is documented in `docs/deployment.md`.

```js
// Behind 1 proxy hop (nginx)
app.set('trust proxy', 1);
```

Without this, `req.ip` is the proxy IP for every request. Consequences: rate limiters key everyone to the same bucket; IP-restricted rules silently disable themselves; audit logs record the proxy IP, not the user.

### Authorization

`[RIGID]` Authorization decisions live in middleware (`middlewares/authz/`), not in handlers. The middleware reads the user, the resource, and decides. Handlers assume the request reached them legitimately.

```js
router.post('/', requireDomain('cows:write'), async (req, res, next) => { ... });
```

`[CONTEXTUAL]` Default authz model: rules table joining users (or groups) to resources (or domains). Roles are convenience bundles over rules. Pick the model up-front; document in `docs/security.md`.

`[GUIDELINE]` Forbid responses include enough context to debug ("Forbidden: cows:write — no matching rule") but not enough to enumerate (don't reveal whether the resource exists).

### Master / admin keys

`[RIGID]` `MASTER_ACCESS_KEY` (or any "bypass everything" key) is **forbidden in production**. The app crashes at boot if `NODE_ENV=production` and the key is present. Master access is a development convenience, not a production tool.

`[RIGID]` Internal service accounts (ingest agents, cron jobs) authenticate via dedicated user accounts with limited scope, not master keys.

### Rate limiting

`[CONTEXTUAL]` Public endpoints are rate-limited. Default: 100 requests/min per IP, 1000/min per authenticated user. Adjust per route.

`[RIGID]` Login and password-reset endpoints are rate-limited more aggressively (5/min per IP) and monitored for spikes.

### Dependencies

`[RIGID]` `npm audit` (or `pip-audit`, etc.) runs in CI. Critical vulnerabilities block merge.

`[GUIDELINE]` Lock file (`package-lock.json`, `poetry.lock`) is committed. Direct dependencies are pinned to a major version (`^1.2.3`); critical security libraries are pinned exactly.

`[GUIDELINE]` New dependencies require justification in the PR: which problem it solves, why no existing tool fits, bundle/runtime cost.

## Examples

### Bad: secret in code

```js
const jwt = require('jsonwebtoken');
const SECRET = 'my-super-secret-key-2024';   // DON'T
function sign(payload) { return jwt.sign(payload, SECRET); }
```

### Good: secret from env, validated at boot

```js
// core/config/env.js
if (!process.env.JWT_SECRET_PRIMARY) {
    console.error('Missing JWT_SECRET_PRIMARY');
    process.exit(1);
}

// core/auth/jwt.js
const PRIMARY = process.env.JWT_SECRET_PRIMARY;
const PREVIOUS = process.env.JWT_SECRET_PREVIOUS;

function sign(payload) {
    return jwt.sign(payload, PRIMARY, { keyid: 'primary' });
}

function verify(token) {
    const decoded = jwt.decode(token, { complete: true });
    const secret = decoded?.header?.kid === 'previous' ? PREVIOUS : PRIMARY;
    return jwt.verify(token, secret);
}
```

## Exceptions

- **Public read-only APIs** (no user data, no writes): much of this doesn't apply. Document the threat model in `docs/security.md` and skip the rules that don't fit.
- **Demo / staging environments**: relaxed rules permitted, but `NODE_ENV` must reflect that and the URL should not look like production.

## Quick check

1. Is `.env` in `.gitignore` and not in any commit?
2. Does the app crash at boot when a required secret is missing?
3. Does the logger redact sensitive fields?
4. Does every endpoint validate input at the boundary?
5. Is the JWT secret rotation procedure documented?
6. Is `trust proxy` set correctly for your topology?
7. Is `MASTER_ACCESS_KEY` absent from your production config?

Seven yeses → you're at the floor. Above the floor is the rest of the security work.
