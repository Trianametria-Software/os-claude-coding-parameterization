# 04. Contrato de API

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend que exponen endpoints HTTP.

## Propósito

El contrato entre tu backend y cualquier consumidor (frontend, móvil, partner). Un contrato es una promesa: mismo input, misma forma de output, para siempre — hasta que subas la versión.

Si tu dev de frontend tiene que preguntar "¿esta vez la respuesta viene envuelta o no?", tu contrato está roto.

## El estándar

### Convenciones de URL

`[RIGID]` Los segmentos de URL son `kebab-case`. Las llaves JSON son `camelCase`. Las columnas de DB son `snake_case`. Tres mundos distintos, tres convenciones distintas — la frontera traduce.

```
GET  /api/aws/health/body-conditions       ← URL: kebab-case
→ { "userId": 42, "lastLogin": "..." }     ← JSON: camelCase
Columna DB: last_login                     ← DB: snake_case
```

`[RIGID]` Las URLs de recurso son sustantivos, en plural, jerárquicas:

```
GET    /api/cows                  ← listar vacas
POST   /api/cows                  ← crear una
GET    /api/cows/:id              ← leer una
PUT    /api/cows/:id              ← actualizar
DELETE /api/cows/:id              ← borrar
GET    /api/cows/:id/transfers    ← sub-recurso
```

Verbos de acción en las URLs se reservan para operaciones **no-CRUD**:

```
POST /api/cows/:id/deactivate
POST /api/sync/inventory
POST /api/jobs/:id/retry
```

`[RIGID]` Versionado: la versión va en el prefijo de URL (`/api/v1/...`), no en headers. Más fácil de debuggear, de hacer grep, de deprecar.

`[CONTEXTUAL]` v1 es implícita (`/api/cows`); v2 es explícita (`/api/v2/cows`). Quédate en v1 para siempre si puedes — la mayoría de proyectos no necesitan v2.

### Formas de respuesta (obligatorias)

`[RIGID]` Cada respuesta usa una de estas formas. Elige del menú; no inventes.

| Operación | Forma | Status |
|-----------|-------|--------|
| Leer item único | El item directo. `{ id, ... }` | 200 |
| Leer paginado | `{ items, pagination: { total, limit, offset, page, pages } }` | 200 |
| Leer lista corta | `[ ... ]` (array plano) | 200 |
| Crear | El item creado. | 201 |
| Actualizar | El item actualizado. | 200 |
| Borrar (hard) | `{ removed: <count> }` | 200 |
| Borrar (soft) | El item actualizado. | 200 |
| Bulk write | `{ success: true, count, items?: [...] }` | 200 |
| Acción / RPC | `{ success: true, ...data }` | 200 |
| Sin contenido | (body vacío) | 204 |

`[RIGID]` Forma de error es siempre `{ error, fields? }`:

```json
// 400
{ "error": "Datos inválidos", "fields": { "name": "required", "age": "must be number" } }

// 401
{ "error": "Unauthorized" }

// 403 — denegación razonada
{ "error": "Forbidden", "domain": "cows:write", "reason": "no matching rule" }

// 404
{ "error": "Not found" }

// 409
{ "error": "Bucket slug already exists" }

// 500
{ "error": "Internal server error" }
```

`[RIGID]` `success: true` **no** aparece en respuestas de error. El status HTTP es la fuente de verdad. Un body con `success: true` y HTTP 500 es un bug.

`[GUIDELINE]` No envuelvas reads exitosos en `{ success: true, data: ... }`. El 200 ya dice éxito.

### Códigos de status

`[RIGID]` Usa el código obvio; no inventes significados.

| Código | Cuándo |
|--------|--------|
| 200 | Read/update/delete exitoso con body. |
| 201 | Create exitoso. Setea header `Location` al nuevo recurso. |
| 204 | Acción exitosa sin body. |
| 400 | Cliente mandó input inválido (validación falló). |
| 401 | No autenticado. |
| 403 | Autenticado pero sin permiso. |
| 404 | El recurso no existe. |
| 409 | Conflicto (duplicado, versión stale, regla de negocio violada). |
| 422 | Usa 400 en su lugar. (Algunos equipos prefieren 422 para semántico vs sintáctico; elige uno y mantente. Default es 400.) |
| 429 | Rate limited. |
| 500 | Bug del servidor o excepción no manejada. |
| 503 | Servicio degradado / dependencia caída. |

`[GUIDELINE]` Evita 418, 451, y otros códigos novedosos. Quédate con el set estándar.

### Paginación

`[RIGID]` Los endpoints paginados aceptan estos query params:

```
?limit=50         # default 50, max 200
&offset=0         # o &page=1 — elige uno por proyecto
&sort=created_at  # nombre de columna
&order=desc       # asc | desc
```

`[RIGID]` Forma de respuesta paginada:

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

`[RIGID]` Tope duro en `limit`. Un cliente pasando `limit=999999` debería obtener `limit=200` (o el max que sea), no un OOM.

### Filtrar, buscar, ordenar

`[GUIDELINE]` Usa params de query string:

```
GET /api/cows?farmId=12&status=active&search=bessie&sort=name&order=asc
```

`[GUIDELINE]` Filtros complejos que no caben en un query string van en un endpoint `POST /search` que toma un body. Documenta.

### Idempotencia

`[CONTEXTUAL]` Endpoints mutantes que pueden reintentarse (webhooks, captura de pagos, consumidores de cola) aceptan un header `Idempotency-Key`. El servidor guarda `(key → response)` por al menos 24h y replay en el reintento.

```
POST /api/payments
Headers:
  Idempotency-Key: 7e1c4f8b-...
```

### Versionando un cambio breaking

`[RIGID]` Un cambio breaking requiere o:
1. Un nuevo prefijo de URL (`/api/v2/...`) manteniendo v1 por al menos un período de deprecación.
2. Un endpoint nuevo (`/api/cows-v2`) solo cuando un recurso cambia.

`[RIGID]` Agregar un campo **no es** breaking. Agregar un query param opcional **no es** breaking. Renombrar un campo, cambiar su tipo, removerlo, o cambiar la forma de la respuesta **es** breaking.

```js
// No breaking — aditivo
{ id, name, breed }                       // v1
{ id, name, breed, age }                  // v1, aumentado

// Breaking — removido y renombrado
{ id, fullName, breed }                   // v2 necesario
```

### Autenticación

`[RIGID]` El esquema de auth está documentado al inicio de `routes/README.md` (o equivalente). Como mínimo:
- Cómo se obtienen los tokens.
- Dónde van (header, cookie).
- Cuánto duran.
- Cómo se revocan.

`[CONTEXTUAL]` Default para APIs cara-a-navegador: HttpOnly cookie con CSRF token. Default service-to-service: `Authorization: Bearer <jwt>`.

`[RIGID]` Nunca aceptes el mismo token en `Authorization` y en cookie a menos que hayas pensado fuerte sobre CSRF. Elige un canal por tipo de consumidor.

### Logging

`[RIGID]` Cada request recibe un request-id (header `X-Request-Id` ecoado en la respuesta). Genera uno si el cliente no mandó. Los logs lo incluyen. El frontend puede citarlo a ops cuando reporta un bug.

## Ejemplos

### Bien: formas predecibles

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

// 400 desde validador
{ "error": "Datos inválidos", "fields": { "name": "required" } }

// 403 desde authz
{ "error": "Forbidden", "domain": "cows:write", "reason": "no matching rule" }
```

### Mal: wrappers inconsistentes

```js
// Mismo proyecto — NO HACER
GET /cows         → { "data": [...], "success": true }
GET /cows/:id     → { "id": 42, "name": "..." }                  // sin envolver esta vez
POST /cows        → { "result": { "id": 43, ... }, "ok": true }  // tercera forma!
```

El frontend ahora tiene que tratar cada endpoint como caso especial. El contrato está roto.

## Excepciones

- **Endpoints GraphQL**: este doc tiene forma REST. Para GraphQL, el contrato es el schema; la regla equivalente de "consistencia de forma" vive en tu guía de diseño de schema.
- **WebSocket / SSE**: las reglas de forma de respuesta no aplican. Define las formas de los eventos en un doc aparte en `docs/api/events.md`.
- **APIs públicas con clientes que pagan**: más estricto — cada cambio breaking requiere período de deprecación (default 90 días) y un changelog público.

## Chequeo rápido

1. ¿Cada endpoint devuelve una de las ocho formas?
2. ¿Los códigos de status son 2xx para éxito, 4xx para error de cliente, 5xx para error de servidor — nunca mezclados?
3. ¿Hay un tope duro en el `limit` de paginación?
4. ¿La forma de error siempre lleva `error` (y opcionalmente `fields`)?
5. ¿Un dev de frontend puede predecir la forma de un endpoint nuevo sin leer código?

Cinco síes → cumples.
