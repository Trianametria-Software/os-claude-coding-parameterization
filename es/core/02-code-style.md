# 02. Estilo de Código

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend.

## Propósito

Cómo se nombran los identificadores, para qué sirve cada archivo, en qué orden aparecen las cosas, qué forma toman los datos al cruzar una frontera. Estas reglas no cambian la arquitectura — la hacen **legible**.

Un dev nuevo debería poder abrir cualquier archivo y predecir qué hay arriba, qué en el medio, qué abajo — antes de leer una sola línea.

## El estándar

### Propósito de archivo

`[RIGID]` Cada archivo tiene exactamente un propósito. El nombre del archivo lo anuncia.

| Patrón | Propósito | Exports permitidos |
|--------|-----------|--------------------|
| `data/models/<dominio>/<nombre>.js` | Una tabla de base de datos. | `{ TABLE, <Name>Schema, <Name> }` |
| `data/schemas/<nombre>.js` | Validadores de input para una entidad. | `{ create, update, [<verb>] }` |
| `data/seeders/<nombre>.js` | Seeder idempotente. | `{ up, down }` |
| `data/packages/<nombre>.js` | Esqueleto DTO para assemblers. | `class <Name>` |
| `services/handlers/<nombre>.js` | CRUD sobre un modelo. | `class <Name>Handler extends BaseHandler` |
| `services/managers/<nombre>.js` | Escritura transaccional multi-modelo. | `class <Name>Manager` |
| `services/assemblers/<nombre>.js` | Constructor DTO de solo lectura. | `class <Name>Assembler` |
| `routes/<area>/<entidad>.js` | Router Express para un recurso. | `router` |
| `middlewares/<concern>/<nombre>.js` | Un concern transversal. | `function` o `{ require, optional }` |
| `core/<area>/<nombre>.js` | Pieza de infra sin estado. | varía; debe ser seguro en `require`-time |
| `scripts/<verbo>_<feature>.js` | Utilidad CLI. | top-level `run().catch(...)`. Sin `module.exports`. |

`[GUIDELINE]` Si la responsabilidad de un archivo no se resume en una sola frase, divídelo.

### Nombrado

`[RIGID]`

| Identificador | Convención | Ejemplo |
|---------------|-----------|---------|
| Archivo (multi-palabra) | `snake_case.js` | `cow_handler.js` |
| Carpeta | `snake_case` | `data/models/reproduction/` |
| Clase | `PascalCase` | `CowHandler`, `TransferManager` |
| Función | `camelCase` | `loadUserPermissions` |
| Variable / propiedad | `camelCase` | `farmIds`, `dateRange` |
| Constante de archivo | `UPPER_SNAKE` | `DEFAULT_LIMIT`, `TABLE` |
| Columna de DB | `snake_case` | `created_at`, `external_source` |
| Segmento de URL | `kebab-case` | `/api/health/body-conditions` |
| Variable de entorno | `UPPER_SNAKE` | `DB_USER`, `JWT_SECRET` |
| Llave JSON de respuesta | `camelCase` | `userId`, `lastLogin` |

`[RIGID]` Variables de una sola letra están prohibidas excepto como índices de loop (`i`, `j`) o en callbacks cortos donde el contexto es inequívoco (`map(x => x.id)`).

`[GUIDELINE]` Los nombres comunican **intención**, no tipo. `users` se lee mejor que `userList`. `cows` mejor que `cowsArray`.

`[GUIDELINE]` Variables booleanas con prefijo `is/has/can/should`: `isActive`, `hasShares`, `canEdit`. Salta el prefijo solo cuando el predicado es obvio (`farmsOfUser` devuelve `[]`, no booleano).

### Orden interno del archivo

`[RIGID]` Cada archivo se lee top-to-bottom en este orden:

```
1. Pragma (opcional, en scripts/)        — 'use strict';
2. require() / import statements         — agrupados, ver abajo
3. Constantes a nivel de archivo (UPPER_SNAKE)
4. Funciones helper (privadas)
5. Clase o valor principal exportado
6. module.exports
```

`[RIGID]` Imports agrupados:

```js
// 1. Built-ins
const fs = require('node:fs');
const path = require('node:path');

// 2. Externos
const { Op } = require('sequelize');
const Joi = require('joi');

// 3. Internos — alfabetizados dentro del grupo
const logger = require('../../core/logger');
const { models, sequelize } = require('../../core/database');
const userSchemas = require('../../data/schemas/users');
```

Línea en blanco entre grupos. Sin mezclar.

`[GUIDELINE]` Dentro de una clase, los métodos se ordenan: `constructor → métodos públicos → métodos privados (#)`.

### Estilo asíncrono

`[RIGID]` Cada operación async usa `async/await`. Las cadenas de promises (`.then()`/`.catch()`) están prohibidas en código de negocio.

Excepciones:
- Pipelines de stream: `readStream.pipe(writeStream).on('error', ...)`.
- Composiciones: `Promise.all([...])`, `Promise.race([...])` — no son cadenas, son composiciones.
- Background fire-and-forget: `storage.delete(path).catch(err => logger.warn(...))` — uso esporádico, siempre con `.catch` explícito.

`[RIGID]` Cada ruta o middleware async maneja su rejection:

```js
// Mal — promise no esperada se vuelve unhandled rejection
router.get('/', (req, res) => {
    handler.findAll();
    res.json([]);
});

// Bien
router.get('/', async (req, res, next) => {
    try {
        const items = await handler.findAll();
        res.json(items);
    } catch (err) { next(err); }
});
```

### Comentarios

`[RIGID]` Solo el **por qué**. Nunca el **qué**.

```js
// Mal — describe lo que hace la siguiente línea
// Loop sobre vacas y agregar sus ids al arreglo
const cowIds = cows.map(c => c.id);

// Bien — explica por qué este enfoque
// Pre-fetcheamos ids antes del segundo query: un join generaría
// producto cartesiano cuando una vaca tiene múltiples shares.
const cowIds = cows.map(c => c.id);
```

`[RIGID]` Sin código comentado en `main`. Usa el historial de git. La única excepción es un `TODO` con referencia de seguimiento:

```js
// TODO(#123): cambiar a Postgres LISTEN/NOTIFY cuando el fanout de ws crezca
```

`[GUIDELINE]` JSDoc solo en:
- Funciones públicas en `core/` (consumidas a lo largo del proyecto).
- Funciones cuya forma de parámetros no es obvia por el nombre.
- Formas de retorno no triviales.

Sáltatelo en wrappers CRUD simples y getters obvios.

### Formas de retorno

`[RIGID]` El código backend devuelve estas formas consistentemente. El frontend nunca debería tener que preguntar "¿esta vez viene envuelto?".

| Operación | Forma |
|-----------|-------|
| Leer item único | El item directo. `{ id, name, ... }` |
| Leer lista paginada | `{ items, pagination: { total, limit, offset, page, pages } }` |
| Leer lista corta | Array plano. |
| Crear | El item creado. HTTP 201. |
| Actualizar | El item actualizado. HTTP 200. |
| Borrar (hard) | `{ removed: <count> }`. HTTP 200. |
| Borrar (soft) | El item actualizado (trátalo como update). |
| Operación bulk | `{ success: true, count, items?: [...] }` |
| Acción / verbo RPC | `{ success: true, ... }` más datos relevantes. |

`[RIGID]` Errores siempre usan `{ error, fields? }`:

```json
{ "error": "Datos inválidos", "fields": { "name": "required" } }
{ "error": "Unauthorized" }
{ "error": "Forbidden", "domain": "cows:write", "reason": "no matching rule" }
{ "error": "Not found" }
```

`[RIGID]` El booleano `success: true` NO aparece en respuestas de error. El status HTTP es la fuente de verdad. Un body con `success: true` y HTTP 500 es un bug.

`[GUIDELINE]` No envuelvas reads exitosos en `{ success: true, data: ... }`. El HTTP 200 ya dice éxito.

### Constantes de archivo

`[RIGID]` Las constantes viven arriba, después de los imports, antes de funciones/clases. `UPPER_SNAKE`, nunca reasignadas.

```js
const REPRODUCTIVE_DAYS = { DX1: 23, DX2: 83, BIRTH: 278 };
const DEFAULT_LIMIT = 50;
const TABLE = 'cows';
```

`[RIGID]` Constantes usadas en más de un archivo viven en `core/constants/<dominio>.js`.

`[GUIDELINE]` Sin números mágicos en código. `if (status === 2)` debería ser `if (status === STATUS.ACTIVE)`.

## Ejemplos

### Mal: responsabilidades mezcladas, sin orden

```js
const router = require('express').Router();
const Joi = require('joi');
const { models } = require('../core/database');

router.post('/', async (req, res) => { ... });

const schema = Joi.object({ ... });

async function create(data) { ... }

module.exports = { create, router, schema };
```

Validador, handler, ruta — todo fusionado. Difícil de navegar. Difícil de testear.

### Bien: un solo propósito, orden predecible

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

## Excepciones

- **Código generado** (migraciones de sequelize, clientes OpenAPI) sigue las convenciones del generador. Mantenlo en `generated/`.
- **Archivos third-party vendoreados** mantienen su estilo original — no reformatees.
- **Archivos de config en la raíz** (`.eslintrc`, `tsconfig.json`) siguen el formato esperado por la herramienta.

## Chequeo rápido

1. ¿Puedes describir este archivo en una frase?
2. ¿Los imports van: built-ins → externos → internos, con líneas en blanco entre?
3. ¿Las constantes son `UPPER_SNAKE` arriba?
4. ¿Cada función async llamada desde una ruta tiene su rejection manejada?
5. ¿Las formas de respuesta son una de las ocho de la tabla?

Cinco síes → cumples.
