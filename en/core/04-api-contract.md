# 04. API Contract

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects exposing HTTP endpoints.

## Purpose

The contract between your backend and any consumer (frontend, mobile, partner). A contract is a promise: same input, same output shape, forever — until you bump the version.

If your frontend dev has to ask "is the response wrapped this time or not?", your contract is broken.

## The standard

### URL conventions

`[RIGID]` URL segments are `kebab-case`. JSON keys are `camelCase`. Database columns are `snake_case`. Three different worlds, three different conventions — the boundary translates.

```
GET  /api/aws/health/body-conditions       ← URL: kebab-case
→ { "userId": 42, "lastLogin": "..." }     ← JSON: camelCase
DB column: last_login                      ← DB: snake_case
```

`[RIGID]` Resource URLs are nouns, plural, hierarchical:

```
GET    /api/cows                  ← list cows
POST   /api/cows                  ← create one
GET    /api/cows/:id              ← read one
PUT    /api/cows/:id              ← update
DELETE /api/cows/:id              ← delete
GET    /api/cows/:id/transfers    ← sub-resource
```

Action verbs in URLs are reserved for **non-CRUD** operations:

```
POST /api/cows/:id/deactivate
POST /api/sync/inventory
POST /api/jobs/:id/retry
```

`[RIGID]` Versioning: the version goes in the URL prefix (`/api/v1/...`), not in headers. Easier to debug, easier to grep, easier to deprecate.

`[CONTEXTUAL]` v1 is implicit (`/api/cows`); v2 is explicit (`/api/v2/cows`). Stay on v1 forever if you can — most projects shouldn't need a v2.

### Response shapes (mandatory)

`[RIGID]` Every response uses one of these shapes. Pick from the menu; don't invent.

| Operation | Shape | Status |
|-----------|-------|--------|
| Read single | The item directly. `{ id, ... }` | 200 |
| Read paginated | `{ items, pagination: { total, limit, offset, page, pages } }` | 200 |
| Read short list | `[ ... ]` (plain array) | 200 |
| Create | The created item. | 201 |
| Update | The updated item. | 200 |
| Delete (hard) | `{ removed: <count> }` | 200 |
| Delete (soft) | The updated item. | 200 |
| Bulk write | `{ success: true, count, items?: [...] }` | 200 |
| Action / RPC | `{ success: true, ...data }` | 200 |
| No content | (empty body) | 204 |

`[RIGID]` Error shape is always `{ error, fields? }`:

```json
// 400
{ "error": "Invalid input", "fields": { "name": "required", "age": "must be number" } }

// 401
{ "error": "Unauthorized" }

// 403 — reasoned denial
{ "error": "Forbidden", "domain": "cows:write", "reason": "no matching rule" }

// 404
{ "error": "Not found" }

// 409
{ "error": "Bucket slug already exists" }

// 500
{ "error": "Internal server error" }
```

`[RIGID]` `success: true` does **not** appear on error responses. The HTTP status is the source of truth. A body with `success: true` and HTTP 500 is a bug.

`[GUIDELINE]` Don't wrap successful reads in `{ success: true, data: ... }`. The 200 already says success.

### Status codes

`[RIGID]` Use the obvious code; do not invent meanings.

| Code | When |
|------|------|
| 200 | Successful read/update/delete with body. |
| 201 | Successful create. Set `Location` header to the new resource. |
| 204 | Successful action with no body. |
| 400 | Client sent invalid input (validation failed). |
| 401 | Not authenticated. |
| 403 | Authenticated but not allowed. |
| 404 | Resource doesn't exist. |
| 409 | Conflict (duplicate, stale version, business rule violated). |
| 422 | Use 400 instead. (Some teams prefer 422 for semantic vs syntactic; pick one and stick with it. Default is 400.) |
| 429 | Rate limited. |
| 500 | Server-side bug or unhandled exception. |
| 503 | Service degraded / dependency down. |

`[GUIDELINE]` Avoid 418, 451, and other novelty codes. Stick to the standard set.

### Pagination

`[RIGID]` Paginated endpoints accept these query params:

```
?limit=50         # default 50, max 200
&offset=0         # or &page=1 — pick one per project
&sort=created_at  # column name
&order=desc       # asc | desc
```

`[RIGID]` Pagination response shape:

```json
{
    "items": [ ... ],
    "pagination": {
        "total": 1234,
        "limit": 50,
        "offset": 100,
        "page": 3,
        "pages": 25
    }
}
```

`[RIGID]` Hard cap on `limit`. A client passing `limit=999999` should get `limit=200` (or whatever your max is), not an OOM.

### Filtering, searching, sorting

`[GUIDELINE]` Use query string params:

```
GET /api/cows?farmId=12&status=active&search=bessie&sort=name&order=asc
```

`[GUIDELINE]` Complex filters that don't fit in a query string belong in a `POST /search` endpoint that takes a body. Document.

### Idempotency

`[CONTEXTUAL]` Mutating endpoints that may be retried (webhooks, payment captures, queue consumers) accept an `Idempotency-Key` header. Server stores `(key → response)` for at least 24h and replays on retry.

```
POST /api/payments
Headers:
  Idempotency-Key: 7e1c4f8b-...
```

### Versioning a breaking change

`[RIGID]` A breaking change requires either:
1. A new URL prefix (`/api/v2/...`) maintaining v1 for at least one deprecation period.
2. A new endpoint (`/api/cows-v2`) only when one resource changes.

`[RIGID]` Adding a field is **not** breaking. Adding an optional query param is **not** breaking. Renaming a field, changing its type, removing it, or changing the response shape **is** breaking.

```js
// Not breaking — additive
{ id, name, breed }                       // v1
{ id, name, breed, age }                  // v1, augmented

// Breaking — removed and renamed
{ id, fullName, breed }                   // v2 needed
```

### Authentication

`[RIGID]` The auth scheme is documented at the top of `routes/README.md` (or equivalent). At minimum:
- How tokens are obtained.
- Where they go (header, cookie).
- How long they live.
- How they are revoked.

`[CONTEXTUAL]` Default for browser-facing APIs: HttpOnly cookie with CSRF token. Default for service-to-service: `Authorization: Bearer <jwt>`.

`[RIGID]` Never accept the same token in both `Authorization` and a cookie unless you've thought hard about CSRF. Pick one channel per consumer type.

### Logging

`[RIGID]` Every request gets a request-id (`X-Request-Id` header echoed in the response). Generate one if the client didn't send it. Logs include it. The frontend can quote it to ops when reporting a bug.

## Examples

### Good: predictable shapes

```js
// GET /api/cows/paginated → 200
{
    "items": [ { "id": 1, "name": "Bessie" }, ... ],
    "pagination": { "total": 128, "limit": 50, "offset": 0, "page": 1, "pages": 3 }
}

// GET /api/cows/42 → 200
{ "id": 42, "name": "Bessie", "stats": { ... } }

// POST /api/cows → 201
{ "id": 43, "name": "Daisy", ... }

// 400 from validator
{ "error": "Invalid input", "fields": { "name": "required" } }

// 403 from authz
{ "error": "Forbidden", "domain": "cows:write", "reason": "no matching rule" }
```

### Bad: inconsistent wrappers

```js
// Same project — DON'T
GET /cows         → { "data": [...], "success": true }
GET /cows/:id     → { "id": 42, "name": "..." }                  // unwrapped this time
POST /cows        → { "result": { "id": 43, ... }, "ok": true }  // third shape!
```

The frontend now has to special-case every endpoint. The contract is broken.

## Exceptions

- **GraphQL endpoints**: this doc is REST-shaped. For GraphQL, the contract is the schema; the equivalent "shape consistency" rule lives in your schema design guide.
- **WebSocket / SSE**: the response-shape rules don't apply. Define event shapes in a separate document at `docs/api/events.md`.
- **Public APIs with paying customers**: stricter — every breaking change requires a deprecation period (default 90 days) and a public changelog.

## Quick check

1. Does every endpoint return one of the eight shapes above?
2. Are status codes 2xx for success, 4xx for client error, 5xx for server error — never mixed?
3. Is there a hard cap on pagination `limit`?
4. Does the error shape always carry `error` (and optionally `fields`)?
5. Can a frontend dev predict the shape of a new endpoint without reading code?

Five yeses → you're compliant.
