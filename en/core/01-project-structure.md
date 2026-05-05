# 01. Project Structure

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects.

## Purpose

Where every kind of code lives, what each layer is responsible for, and how layers may talk to each other. Get this wrong and the codebase rots from the inside; get it right and most other rules apply themselves.

If a junior dev opens a folder, they should be able to predict what's inside without reading any code.

## The standard

### Folder topology

`[RIGID]` Every project has these top-level folders. The names matter; do not rename them to "make them clearer" — uniformity across projects is the point.

```
project_root/
├── core/              Stateless infrastructure: config, logger, db client, cache.
│                      Knows nothing about your domain.
├── data/              Schemas, models, seeders, payload skeletons.
│   ├── models/        Database table definitions.
│   ├── schemas/       Input validators (Joi, Zod, etc.).
│   ├── seeders/       Initial / reference data.
│   └── packages/      Plain DTO classes filled by assemblers.
├── services/          Business logic. Where the project's value lives.
│   ├── handlers/      Thin CRUD over a single model.
│   ├── managers/      Transactional, multi-model writes.
│   ├── assemblers/    Read-only multi-model payload builders.
│   └── <domain>/      Domain helpers (auth, billing, ingest, ...).
├── routes/            HTTP boundary. Thin. One file per resource.
├── middlewares/       Cross-cutting HTTP concerns (one per file).
├── scripts/           CLI utilities (sync, seed, reconcile, migrate).
├── storage/           Gitignored. File storage, logs, runtime artifacts.
├── docs/              Architecture, business rules, decision records.
│   └── decisions/     One file per architectural decision.
├── .claude/           Agent-specific config (committed).
├── .tts/              These standards (gitignored or vendored).
├── app.js             HTTP framework setup. Mounts routes, middlewares.
├── index.js           Process entry. Loads caches, starts the server.
├── package.json
├── README.md
├── CLAUDE.md          Project-specific notes for the agent.
└── .env.example
```

`[CONTEXTUAL]` The framework, ORM, and runtime are project decisions. Express + Sequelize + Postgres is the default. FastAPI + SQLAlchemy + Postgres, or Spring + JPA, etc., are valid — the **shape** of the topology is what's `[RIGID]`, the tech is `[CONTEXTUAL]`.

`[GUIDELINE]` `index.js` should be tiny — under 30 lines. Its only job is to crash loudly on a bad boot. All real setup lives in `app.js`.

### Layer responsibilities

`[RIGID]` Every layer has a single named responsibility. No layer borrows another layer's job.

| Layer | Responsible for | Forbidden from |
|-------|-----------------|----------------|
| **routes** | HTTP request/response only. Read `req`, validate URL params, delegate, format response. | Touching the database. More than ~10 lines of logic. |
| **handlers** | Thin CRUD over **one** model. | Multi-model writes. Business rules. Side effects beyond their model. |
| **managers** | Transactional multi-model writes. Owns the transaction. Rolls back on any failure. | HTTP concerns. Knowing about `req`/`res`. Read-only operations. |
| **assemblers** | Read-only payload building across multiple models. Joins in memory, shapes the result. | Mutations. Throwing on missing data — return `null`/empty. |
| **packages** | Plain DTO classes that define the shape of an assembled payload. | Reading from the database. Validation. Logic. |
| **models** | Schema definition (columns, indexes, associations). | Methods that contain business rules. Calling other layers. |
| **core/** | Stateless infrastructure: config, logger, db client, security primitives. | Importing from `data/`, `services/`, or `routes/`. |
| **middlewares/** | One cross-cutting concern per file: auth, error envelope, rate limit. | Domain logic. |
| **services/<domain>/** | Domain helpers that don't fit handler/manager/assembler. | Becoming a dumping ground. Each subfolder needs a one-line README. |

### Layer communication rules

`[RIGID]` Allowed direction of imports:

```
routes      → handlers, managers, assemblers, services/*
handlers    → models, core/*
managers    → handlers, assemblers, models, core/*, services/*
assemblers  → models, data/packages/*, core/*
core/*      → core/* (siblings only)
middlewares → core/*, services/* (only when truly needed)
data/*      → (nothing — pure declarative)
```

`[RIGID]` Forbidden:

- `routes → models` (skips the layer that owns business logic).
- `core/* → services/*` (would invert the dependency).
- `handlers → managers` (would invert the orchestration).
- Two `services/<domain>/` siblings importing each other (creates hidden coupling).

If you find yourself wanting one of these, stop and reorganize. Usually the answer is "extract a helper to `core/`" or "the manager should call both".

## Examples

### Bad: business logic in routes

```js
// routes/cows.js — DON'T
router.post('/', async (req, res) => {
    const cow = await models.Cow.create(req.body);
    await models.AuditLog.create({ action: 'cow.create', cowId: cow.id });
    if (req.body.notifyOwner) await sendEmail(cow.owner);
    res.status(201).json(cow);
});
```

The route knows about the model, the audit log, and email side effects. Three responsibilities in one place. Untestable, unreusable, unauditable.

### Good: each layer does its job

```js
// routes/cows.js
router.post('/', async (req, res, next) => {
    try {
        const cow = await cowManager.create(req.body, { actor: req.user });
        res.status(201).json(cow);
    } catch (err) { next(err); }
});

// services/managers/cow.js
class CowManager {
    async create(payload, { actor }) {
        return sequelize.transaction(async (tx) => {
            const cow = await this.handler.create(payload, { transaction: tx });
            await this.audit.log('cow.create', { cowId: cow.id, actorId: actor.id }, tx);
            if (payload.notifyOwner) {
                queueJob('email.notifyOwner', { cowId: cow.id });
            }
            return cow;
        });
    }
}
```

Route is 5 lines. Manager owns the transaction, the side effects, and the orchestration. The email is queued, not awaited — failure of the email won't roll back the cow creation.

## Exceptions

- **Microframework / function-as-a-service projects** (single endpoint, single file): the topology collapses. Document it in `CLAUDE.md` so contributors know.
- **Legacy projects under migration**: the rule applies to new code; existing code can stay until touched.
- **Read-only services** (e.g., a public health metrics API) may not need `managers/` at all.

## Quick check

Before opening a PR, ask:

1. Could a new dev guess where each new file should go without asking?
2. Does any route file have more than ~10 lines per handler?
3. Does any file in `core/` import from `services/` or `data/models/`?

Three "yes/no/no" → you're compliant.
