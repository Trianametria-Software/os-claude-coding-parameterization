# 02. Code Style

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects.

## Purpose

How identifiers are named, what each file is for, in what order things appear, what shape data takes when it crosses a boundary. These rules don't change architecture — they make the architecture **readable**.

A new dev should be able to open any file and predict what's at the top, what's in the middle, what's at the bottom — before reading a single line.

## The standard

### File purpose

`[RIGID]` Each file has exactly one purpose. The file name announces it.

| File pattern | Purpose | Allowed exports |
|--------------|---------|-----------------|
| `data/models/<domain>/<name>.js` | One database table. | `{ TABLE, <Name>Schema, <Name> }` |
| `data/schemas/<name>.js` | Input validators for one entity. | `{ create, update, [<verb>] }` |
| `data/seeders/<name>.js` | Idempotent seeder. | `{ up, down }` |
| `data/packages/<name>.js` | DTO skeleton for assemblers. | `class <Name>` |
| `services/handlers/<name>.js` | CRUD over one model. | `class <Name>Handler extends BaseHandler` |
| `services/managers/<name>.js` | Transactional multi-model write. | `class <Name>Manager` |
| `services/assemblers/<name>.js` | Read-only DTO builder. | `class <Name>Assembler` |
| `routes/<area>/<entity>.js` | Express router for one resource. | `router` |
| `middlewares/<concern>/<name>.js` | One cross-cutting concern. | `function` or `{ require, optional }` |
| `core/<area>/<name>.js` | Stateless infra piece. | varies; must be `require`-time safe |
| `scripts/<verb>_<feature>.js` | CLI utility. | top-level `run().catch(...)`. No `module.exports`. |

`[GUIDELINE]` If a file's responsibility cannot be summarized in one sentence, split it.

### Naming

`[RIGID]`

| Identifier | Convention | Example |
|------------|-----------|---------|
| File name (multi-word) | `snake_case.js` | `cow_handler.js` |
| Folder | `snake_case` | `data/models/reproduction/` |
| Class | `PascalCase` | `CowHandler`, `TransferManager` |
| Function | `camelCase` | `loadUserPermissions` |
| Variable / property | `camelCase` | `farmIds`, `dateRange` |
| File-level constant | `UPPER_SNAKE` | `DEFAULT_LIMIT`, `TABLE` |
| Database column | `snake_case` | `created_at`, `external_source` |
| URL segment | `kebab-case` | `/api/health/body-conditions` |
| Environment variable | `UPPER_SNAKE` | `DB_USER`, `JWT_SECRET` |
| JSON response key | `camelCase` | `userId`, `lastLogin` |

`[RIGID]` Single-letter variables are forbidden except as loop indices (`i`, `j`) or in short callbacks where context is unambiguous (`map(x => x.id)`).

`[GUIDELINE]` Names communicate **intent**, not type. `users` reads better than `userList`. `cows` better than `cowsArray`.

`[GUIDELINE]` Boolean variables are `is/has/can/should`-prefixed: `isActive`, `hasShares`, `canEdit`. Skip the prefix only when the predicate is obvious (`farmsOfUser` returns `[]`, not a boolean).

### Internal file order

`[RIGID]` Every file reads top-to-bottom in this order:

```
1. Pragma (optional, in scripts/)        — 'use strict';
2. require() / import statements         — grouped, see below
3. File-level constants (UPPER_SNAKE)
4. Helper functions (private)
5. Class or main exported value
6. module.exports
```

`[RIGID]` Imports are grouped:

```js
// 1. Built-ins
const fs = require('node:fs');
const path = require('node:path');

// 2. External
const { Op } = require('sequelize');
const Joi = require('joi');

// 3. Internal — alphabetized within the group
const logger = require('../../core/logger');
const { models, sequelize } = require('../../core/database');
const userSchemas = require('../../data/schemas/users');
```

A blank line between groups. No mixing.

`[GUIDELINE]` Within a class, methods are ordered: `constructor → public methods → private methods (#-prefixed)`.

### Async style

`[RIGID]` Every async operation uses `async/await`. Promise chains (`.then()`/`.catch()`) are forbidden in business code.

Exceptions:
- Stream pipelines: `readStream.pipe(writeStream).on('error', ...)`.
- Compositions: `Promise.all([...])`, `Promise.race([...])` — these aren't chains, they're composers.
- Background fire-and-forget: `storage.delete(path).catch(err => logger.warn(...))` — used sparingly, always with explicit `.catch`.

`[RIGID]` Every async route or middleware handles its rejection:

```js
// Bad — unawaited promise becomes unhandled rejection
router.get('/', (req, res) => {
    handler.findAll();
    res.json([]);
});

// Good
router.get('/', async (req, res, next) => {
    try {
        const items = await handler.findAll();
        res.json(items);
    } catch (err) { next(err); }
});
```

### Comments

`[RIGID]` Only the **why**. Never the **what**.

```js
// Bad — describes what the next line does
// Loop through cows and add their ids to the array
const cowIds = cows.map(c => c.id);

// Good — explains why this approach
// Pre-fetch ids before the second query: a join would generate a
// cartesian product when a cow has multiple shares.
const cowIds = cows.map(c => c.id);
```

`[RIGID]` No commented-out code in `main`. Use git history. The only exception is a `TODO` with a tracking reference:

```js
// TODO(#123): switch to Postgres LISTEN/NOTIFY when ws fanout grows
```

`[GUIDELINE]` JSDoc only on:
- Public functions in `core/` (consumed across the project).
- Functions whose parameter shape isn't obvious from the name.
- Non-trivial return shapes.

Skip it on simple CRUD wrappers and obvious getters.

### Return shapes

`[RIGID]` Backend code returns these shapes consistently. The frontend should never have to ask "is it wrapped?".

| Operation | Shape |
|-----------|-------|
| Read single item | The item directly. `{ id, name, ... }` |
| Read paginated list | `{ items, pagination: { total, limit, offset, page, pages } }` |
| Read short list | Plain array. |
| Create | The created item. HTTP 201. |
| Update | The updated item. HTTP 200. |
| Delete (hard) | `{ removed: <count> }`. HTTP 200. |
| Delete (soft) | The updated item (treat as update). |
| Bulk operation | `{ success: true, count, items?: [...] }` |
| Action / RPC verb | `{ success: true, ... }` plus relevant data. |

`[RIGID]` Errors always use `{ error, fields? }`:

```json
{ "error": "Invalid input", "fields": { "name": "required" } }
{ "error": "Unauthorized" }
{ "error": "Forbidden", "domain": "cows:write", "reason": "no matching rule" }
{ "error": "Not found" }
```

`[RIGID]` Boolean `success: true` does NOT appear on error responses. The HTTP status is the source of truth. A body with `success: true` and HTTP 500 is a bug.

`[GUIDELINE]` Don't wrap successful reads in `{ success: true, data: ... }`. The HTTP 200 is the success signal.

### File-level constants

`[RIGID]` Constants live at the top, after imports, before functions/classes. `UPPER_SNAKE`, never reassigned.

```js
const REPRODUCTIVE_DAYS = { DX1: 23, DX2: 83, BIRTH: 278 };
const DEFAULT_LIMIT = 50;
const TABLE = 'cows';
```

`[RIGID]` Constants used in more than one file live in `core/constants/<domain>.js`.

`[GUIDELINE]` No magic numbers in code. `if (status === 2)` should be `if (status === STATUS.ACTIVE)`.

## Examples

### Bad: mixed responsibilities, no order

```js
const router = require('express').Router();
const Joi = require('joi');
const { models } = require('../core/database');

router.post('/', async (req, res) => { ... });

const schema = Joi.object({ ... });

async function create(data) { ... }

module.exports = { create, router, schema };
```

Validator, handler, route — all fused. Hard to navigate. Hard to test.

### Good: single purpose, predictable order

```js
'use strict';

const { Op } = require('sequelize');

const { models, sequelize } = require('../../core/database');
const logger = require('../../core/logger');

const DEFAULT_INCOMING_WINDOW = 7;

function isOverdue(date, days, today = new Date()) {
    return new Date(date.getTime() + days * 86400000) <= today;
}

class TransferManager {
    constructor() {
        this.Transfer = models.Transfer;
    }

    async sync(payload) { ... }

    async #applySideEffects(t, e, tx) { ... }
}

module.exports = TransferManager;
```

## Exceptions

- **Generated code** (sequelize migrations, OpenAPI clients) follows the generator's conventions. Keep it in `generated/`.
- **Vendored third-party files** keep their original style — don't reformat.
- **Root config files** (`.eslintrc`, `tsconfig.json`) follow the tool's expected format.

## Quick check

1. Can you describe this file in one sentence?
2. Do imports go: built-ins → external → internal, with blank lines between?
3. Are constants `UPPER_SNAKE` at the top?
4. Does every async function called from a route have its rejection handled?
5. Are response shapes one of the eight in the table above?

Five yeses → you're compliant.
