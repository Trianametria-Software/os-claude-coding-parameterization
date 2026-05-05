# 06. Operations

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects intended to run in production.

## Purpose

Everything between "the code works on my laptop" and "the code keeps working in production for the next two years": deployment, configuration, logging, backups, monitoring, scripts, and the discipline around them.

This is the doc novice devs skip, regret skipping, and come back to after the first incident.

## The standard

### Configuration

`[RIGID]` Configuration comes from environment variables. Hard-coded environment-specific values (URLs, feature flags, ports) are forbidden.

`[RIGID]` `.env.example` is committed and lists every variable with a placeholder, a one-line comment, and (when relevant) a default:

```env
# core
NODE_ENV=development             # development | staging | production
PORT=3000
LOG_LEVEL=info                   # debug | info | warn | error
TZ=America/Bogota

# database
DATABASE_URL=postgres://user:pass@host:5432/dbname
DB_SSL=false
SQL_LOG=false

# auth
JWT_SECRET_PRIMARY=replace-me
JWT_SECRET_PREVIOUS=
```

`[GUIDELINE]` Group variables by concern with comment headers (`# core`, `# database`, `# auth`).

### Logging

`[RIGID]` Use a structured logger (JSON output in production, pretty-print in dev). Examples: `pino`, `winston`, `bunyan`, Python `structlog`.

`[RIGID]` Every log line carries:
- `level` (debug/info/warn/error)
- `time` (ISO 8601)
- `requestId` (when in a request context)
- `msg` (human-readable)
- Domain context (`userId`, `farmId`, `cowId`, ...)

`[RIGID]` Log levels mean:
| Level | When |
|-------|------|
| `error` | An unrecoverable problem; humans should look. Pages on-call if configured. |
| `warn` | Something unexpected but the system handled it. Trend matters. |
| `info` | Normal operation milestones (boot, request completed, job finished). |
| `debug` | Verbose diagnostic. Off by default in production. |

`[GUIDELINE]` Logs are not the audit trail. The audit trail is a database table (`audit_logs`) with strict schema. Logs can be dropped; audit cannot.

### Audit

`[CONTEXTUAL]` Projects that touch money, health, identity, or anything regulated have an `audit_logs` table:

```
audit_logs(
  id, created_at, actor_id, action, resource_type, resource_id,
  ip, user_agent, request_id, payload jsonb, result varchar
)
```

`[GUIDELINE]` Audit retention: keep granular live for one or two quarters, then archive (JSONL + zstd) to long-term object storage and purge. Document the policy in `docs/operations.md`.

### Backups

`[RIGID]` Every production project has automated database backups. Minimum:
1. **Daily logical backup** (`pg_dump --format=custom` or equivalent).
2. **Off-site storage** (S3, R2, Backblaze, etc.). Provider snapshots are not enough — they vanish if the provider account is lost.
3. **Retention**: 7 daily + 4 weekly + 12 monthly minimum.
4. **Encryption at rest** with a key stored separately from the backup.
5. **Documented restore procedure** in `docs/runbooks/restore.md`, with exact commands.
6. **Tested restore at least once per quarter**. Untested backups are a hope, not a backup.
7. **Monitoring**: alert if no backup in last 36 hours.

### Scripts (`scripts/`)

`[RIGID]` Every long-running or destructive script accepts:

| Flag | Behavior |
|------|----------|
| `--dry-run` | Preview the changes; write nothing. |
| `--force` | Override a production guard (only for known scripts). |
| `--verbose` | Verbose output, full SQL log. |
| `--help` | Usage and examples. |

`[RIGID]` Production guard:

```js
// scripts/_lib/guards.js
function requireExplicitProdConfirm() {
    if (process.env.NODE_ENV !== 'production') return;
    if (process.env.SYNC_FORCE !== 'yes') {
        console.error('Refusing to run in production. Pass SYNC_FORCE=yes to proceed.');
        process.exit(1);
    }
    console.warn('!! Running in production with SYNC_FORCE=yes !!');
}
```

`[RIGID]` Audit trail of script runs: `_meta_sync` and `_meta_migrations` tables capture every run (script name, target, started_at, finished_at, status, host, git_sha).

`[GUIDELINE]` Each script is one verb-feature pair: `sync_audit.js`, `seed_users.js`, `reconcile_balances.js`. No script does two things.

### Health checks

`[RIGID]` Every service exposes:

```
GET /health        → 200 if process is up
GET /health/ready  → 200 if dependencies (db, cache, queues) are reachable
```

Liveness (`/health`) returns immediately. Readiness (`/health/ready`) actually pings the database. Load balancers use the right one for the right purpose.

### Graceful shutdown

`[RIGID]` On `SIGTERM`, the server:
1. Stops accepting new connections.
2. Drains in-flight requests (with a timeout, default 30s).
3. Closes database / queue connections.
4. Exits 0.

```js
process.on('SIGTERM', async () => {
    server.close();
    await sequelize.close();
    process.exit(0);
});
```

Without this, deploys cause user-visible 500s.

### Deployment

`[RIGID]` Deployments are documented in `docs/deployment.md`:
- How the build is produced.
- Where it runs.
- How environment variables are populated.
- How to roll back.

`[RIGID]` `main` branch is always deployable. Failing CI on `main` is a P1 incident.

`[CONTEXTUAL]` CI on every PR runs at minimum: install, parse-check, lint, tests. Required PR review before merge. Branch protection on `main`.

### Observability

`[GUIDELINE]` Production projects expose minimal metrics: request rate, error rate, p50/p95/p99 latency. Tools: Prometheus + Grafana, Datadog, OpenTelemetry. Pick one per org and stick with it.

`[GUIDELINE]` Errors are aggregated in one place (Sentry, Rollbar, GlitchTip). Every uncaught exception in production posts there with the request-id.

### Time and timezone

`[RIGID]` The server timezone (`TZ` env var) is set explicitly to the project's primary operations timezone (e.g., `America/Bogota`). Document in `docs/deployment.md`. Defaults to the developer team's timezone if no other constraint exists.

`[RIGID]` All datetime DB columns are timezone-aware (`TIMESTAMPTZ` in Postgres). Date construction from user input goes through a single helper:

```js
// core/utils/date.js
function parseLocalDate(input) {
    // Treats "YYYY-MM-DD" as midnight in TZ_DEFAULT, not UTC.
    // Treats ISO with offset normally.
}
```

Test: a fixture with date `"2026-03-10"` submitted at 23:00 UTC must persist as `"2026-03-10"` in queries that filter by date in local time, regardless of server clock.

## Examples

### Good: a production-grade boot

```js
// index.js
require('./core/config/env').validate();      // crash if missing required vars
const app = require('./app');
const { sequelize } = require('./core/database');
const logger = require('./core/logger');

async function start() {
    await sequelize.authenticate();
    const port = process.env.PORT || 3000;
    const server = app.listen(port, () => logger.info({ port }, 'server up'));

    process.on('SIGTERM', async () => {
        logger.info('SIGTERM — draining');
        server.close();
        await sequelize.close();
        process.exit(0);
    });
}

start().catch(err => {
    logger.error({ err }, 'boot failed');
    process.exit(1);
});
```

29 lines, all the right things: validation, structured logging, graceful shutdown, loud crash on boot failure.

### Bad: silent boot, no shutdown handling

```js
const app = require('./app');
app.listen(3000);   // hopes for the best
```

## Exceptions

- **Internal tools used by ≤5 people**: backup and observability rules can be relaxed. Health checks and graceful shutdown still apply.
- **Static read-only APIs (e.g., a public RSS feed)**: many rules collapse. Document the actual operational posture.
- **Serverless / FaaS**: the runtime owns the boot/shutdown lifecycle. Adapt the rules: there's no `SIGTERM` to handle, but there *is* a cold-start cost to consider.

## Quick check

1. Is `.env.example` complete and committed?
2. Are logs structured JSON with `requestId`?
3. Does the service expose `/health` and `/health/ready`?
4. Does it handle `SIGTERM` gracefully?
5. Are there automated daily backups, and have you restored from one in the last quarter?
6. Do scripts have `--dry-run` and a production guard?
7. Is the timezone set explicitly and documented?

Seven yeses → you can sleep at night.
