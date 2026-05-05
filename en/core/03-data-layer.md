# 03. Data Layer

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects with a database.

## Purpose

How the database is shaped, how it's accessed, how it's seeded, and how schema changes are made safely. The data layer is the layer most expensive to get wrong — schema mistakes outlive the developer who made them.

## The standard

### Schema

`[RIGID]` Every table has these columns by default:

| Column | Type | Notes |
|--------|------|-------|
| `id` | integer (auto-incrementing) or UUID | Primary key. Pick one strategy per project, document in `CLAUDE.md`. |
| `created_at` | timestamp with time zone | Auto-set on insert. |
| `updated_at` | timestamp with time zone | Auto-set on insert and update. |

`[RIGID]` Every timestamp column is **timezone-aware** (Postgres `TIMESTAMPTZ`, equivalent in your DB). Date-only fields (birthdate) may use `DATE`. Never use a naive `TIMESTAMP` for an event in time.

`[RIGID]` Foreign keys are typed correctly and indexed:
- `<other_table>_id` matches the type of `<other_table>.id`.
- An index exists on every foreign key. Most ORMs do this automatically; verify.

`[CONTEXTUAL]` Soft-delete vs hard-delete:
- **Default**: hard-delete. Simpler, less surprising.
- **Soft-delete** (`deleted_at` timestamp + filter on every query) only when audit/reversal is a real product requirement. Document the choice in the model file.

`[GUIDELINE]` Column names: `snake_case`. JSON properties exposed by the API: `camelCase`. The ORM does the mapping.

### Models

`[RIGID]` One model per file: `data/models/<domain>/<name>.js`.

`[RIGID]` Models are **declarative only**. No methods that contain business rules. No calls to other layers.

```js
// Good
class Cow extends Model {
    static config(sequelize) {
        Cow.init(CowSchema, { sequelize, tableName: TABLE, timestamps: true });
    }

    static associate({ Farm, Owner }) {
        Cow.belongsTo(Farm, { foreignKey: 'farm_id' });
        Cow.belongsTo(Owner, { foreignKey: 'owner_id' });
    }
}
```

```js
// Bad — model knows about email and audit
class Cow extends Model {
    async transferOwnership(newOwnerId) {
        this.owner_id = newOwnerId;
        await this.save();
        await sendEmail(...);
        await AuditLog.create(...);
    }
}
```

`[RIGID]` Validation lives in `data/schemas/`, **not** in the model. The model trusts what reaches it; the schema layer enforces shape at the boundary.

### Querying

`[RIGID]` Direct `models.X.<query>(...)` calls are confined to **handlers** and **assemblers**. Routes never query directly.

`[RIGID]` Concurrent-safe write patterns:

- **Forbidden in concurrent paths**: `findOrCreate`. It's racy. Two callers can both `find → none, create → conflict`.
- **Use instead**:

```js
// "Insert, update on conflict"
await Model.upsert(
    { code, group_id, label },
    { conflictFields: ['code', 'group_id'] }
);

// "Insert, do nothing on conflict"
await Model.create(payload, { ignoreDuplicates: true });

// "Read latest, then conditionally write" — wrap in transaction with row lock:
await sequelize.transaction(async (tx) => {
    const row = await Model.findOne({ where, transaction: tx, lock: tx.LOCK.UPDATE });
    if (!row) await Model.create(payload, { transaction: tx });
});
```

In purely sequential CLI scripts, `findOrCreate` is permitted but discouraged — it has no edge over `upsert` and trains bad habits.

`[GUIDELINE]` N+1 queries are forbidden in production code paths. Use `include` (eager loading) or pre-fetch ids and batch.

`[GUIDELINE]` Bare `SELECT *` is fine in handlers (the model defines the shape) but assemblers should pick the columns they actually use when payloads are large.

### Seeders

`[RIGID]` Every seeder is **idempotent** by default — safe to run twice. Use `findOrCreate` (sequential context) or `upsert`. A seeder that produces duplicates on the second run is a bug.

`[RIGID]` Seeders that bulk-insert (`bulkCreate`) require an explicit `--bulk` flag and a documented opt-out reason. Bulk-insert is non-idempotent and easy to misuse.

```js
// data/seeders/permissions.js
async function up() {
    for (const item of PERMISSIONS) {
        await models.Permission.upsert(item, { conflictFields: ['code'] });
    }
}
```

### Migrations / schema changes

`[RIGID]` `model.sync({ alter: true })` is permitted **only for additive changes**: new table, new nullable column without default, new index. Anything else (rename, type change, drop, add NOT NULL with existing data) requires an explicit migration file.

`[RIGID]` Migrations live in `scripts/migrations/YYYY-MM-DD-<slug>.js` with `up(qi, sequelize)` and `down(qi, sequelize)`. Tracked in a `_meta_migrations` table.

`[RIGID]` Production guard: any sync or migration script refuses to run when `NODE_ENV=production` unless an explicit `--force` (or env `SYNC_FORCE=yes`) is passed. Print a warning even when forced.

```js
// scripts/sync_audit.js
require('./_lib/guards').requireExplicitProdConfirm();
require('./_lib/sync')('sync_audit', ['AuditLog']);
```

### Boot validation

`[RIGID]` The app crashes loudly at boot if any required env var is missing. No `postgres://undefined:undefined@undefined`.

```js
// core/config/env.js
const REQUIRED = ['DB_USER', 'DB_PASSWORD', 'DB_HOST', 'DB_PORT', 'DB_DATABASE'];
const missing = REQUIRED.filter(k => !process.env[k]);
if (missing.length) {
    console.error(`Missing required env vars: ${missing.join(', ')}`);
    process.exit(1);
}
```

`[GUIDELINE]` Prefer a single `DATABASE_URL` over per-key env vars. Easier to rotate, plays well with managed Postgres providers.

### Production-grade ORM config

`[RIGID]` Production Sequelize (or equivalent) options:

```js
new Sequelize(uri, {
    pool: { max: 20, min: 2, acquire: 30000, idle: 10000 },
    retry: { max: 3 },
    dialectOptions: process.env.DB_SSL === 'true' ? { ssl: { rejectUnauthorized: false } } : {},
    logging: process.env.SQL_LOG === 'true' ? console.log : false,
});
```

Adjust `pool.max` to your server's CPU/memory. The point is: do not ship defaults to production.

## Examples

### Bad: handler doing manager's job

```js
class CowHandler extends BaseHandler {
    async create(payload) {
        const cow = await this.model.create(payload);
        await models.AuditLog.create({ cowId: cow.id });   // multi-model write in handler
        return cow;
    }
}
```

### Good: handler stays thin

```js
class CowHandler extends BaseHandler {
    async create(payload, opts) {
        return this.model.create(payload, opts);
    }
}

class CowManager {
    async create(payload, { actor }) {
        return sequelize.transaction(async (tx) => {
            const cow = await this.cowHandler.create(payload, { transaction: tx });
            await this.auditHandler.log('cow.create', { cowId: cow.id }, { transaction: tx });
            return cow;
        });
    }
}
```

## Exceptions

- **Read-only services / OLAP layers**: schemas may live elsewhere (e.g., dbt models). Document.
- **Event sourcing / CQRS**: this standard assumes a CRUD-shaped relational DB. If your project is event-sourced, copy this doc and rewrite the relevant sections.

## Quick check

1. Does every table have `id`, `created_at`, `updated_at`?
2. Are timestamps timezone-aware?
3. Are seeders idempotent?
4. Is `findOrCreate` absent from any code path that may run concurrently?
5. Does the app crash loudly at boot when env vars are missing?
6. Are non-additive schema changes in `scripts/migrations/`, not `alter: true`?

Six yeses → you're compliant.
