# 03. Capa de Datos

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend con base de datos.

## Propósito

Cómo se forma la base de datos, cómo se accede, cómo se siembra, y cómo se hacen cambios de schema con seguridad. La capa de datos es la capa más cara de equivocar — los errores de schema sobreviven al dev que los hizo.

## El estándar

### Schema

`[RIGID]` Cada tabla tiene estas columnas por defecto:

| Columna | Tipo | Notas |
|---------|------|-------|
| `id` | entero (auto-incremental) o UUID | Llave primaria. Elige una estrategia por proyecto, documenta en `CLAUDE.md`. |
| `created_at` | timestamp con timezone | Auto-set en insert. |
| `updated_at` | timestamp con timezone | Auto-set en insert y update. |

`[RIGID]` Cada columna timestamp es **timezone-aware** (Postgres `TIMESTAMPTZ`, equivalente en tu DB). Campos solo-fecha (cumpleaños) pueden usar `DATE`. Nunca uses un `TIMESTAMP` naive para un evento en el tiempo.

`[RIGID]` Las foreign keys están bien tipadas e indexadas:
- `<otra_tabla>_id` matchea el tipo de `<otra_tabla>.id`.
- Existe un índice en cada FK. La mayoría de ORMs lo hacen automáticamente; verifica.

`[CONTEXTUAL]` Soft-delete vs hard-delete:
- **Default**: hard-delete. Más simple, menos sorpresas.
- **Soft-delete** (timestamp `deleted_at` + filtro en cada query) solo cuando auditoría/reversibilidad es un requisito real del producto. Documenta la elección en el archivo del modelo.

`[GUIDELINE]` Nombres de columna: `snake_case`. Propiedades JSON expuestas por la API: `camelCase`. El ORM hace el mapeo.

### Modelos

`[RIGID]` Un modelo por archivo: `data/models/<dominio>/<nombre>.js`.

`[RIGID]` Los modelos son **solo declarativos**. Sin métodos que contengan reglas de negocio. Sin llamadas a otras capas.

```js
// Bien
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
// Mal — el modelo sabe de email y audit
class Cow extends Model {
    async transferOwnership(newOwnerId) {
        this.owner_id = newOwnerId;
        await this.save();
        await sendEmail(...);
        await AuditLog.create(...);
    }
}
```

`[RIGID]` La validación vive en `data/schemas/`, **no** en el modelo. El modelo confía en lo que le llega; la capa de schemas garantiza la forma en la frontera.

### Querying

`[RIGID]` Las llamadas directas `models.X.<query>(...)` están confinadas a **handlers** y **assemblers**. Las rutas nunca consultan directamente.

`[RIGID]` Patrones de escritura concurrent-safe:

- **Prohibido en caminos concurrentes**: `findOrCreate`. Es racy. Dos llamadores pueden ambos `find → none, create → conflict`.
- **Usa en su lugar**:

```js
// "Insertar, actualizar en conflicto"
await Model.upsert(
    { code, group_id, label },
    { conflictFields: ['code', 'group_id'] }
);

// "Insertar, no hacer nada en conflicto"
await Model.create(payload, { ignoreDuplicates: true });

// "Leer último, escribir condicionalmente" — envolver en transacción con row lock:
await sequelize.transaction(async (tx) => {
    const row = await Model.findOne({ where, transaction: tx, lock: tx.LOCK.UPDATE });
    if (!row) await Model.create(payload, { transaction: tx });
});
```

En scripts CLI puramente secuenciales, `findOrCreate` se permite pero se desaconseja — no tiene ventaja sobre `upsert` y entrena malos hábitos.

`[GUIDELINE]` Queries N+1 están prohibidas en caminos de código de producción. Usa `include` (eager loading) o pre-fetch ids y haz batch.

`[GUIDELINE]` `SELECT *` sin más está bien en handlers (el modelo define la forma) pero los assemblers deberían elegir las columnas que realmente usan cuando los payloads son grandes.

### Seeders

`[RIGID]` Cada seeder es **idempotente** por defecto — seguro de correr dos veces. Usa `findOrCreate` (contexto secuencial) o `upsert`. Un seeder que produce duplicados al segundo run es un bug.

`[RIGID]` Seeders que hacen bulk-insert (`bulkCreate`) requieren un flag explícito `--bulk` y razón documentada para opt-out. El bulk-insert es no-idempotente y fácil de mal usar.

```js
// data/seeders/permissions.js
async function up() {
    for (const item of PERMISSIONS) {
        await models.Permission.upsert(item, { conflictFields: ['code'] });
    }
}
```

### Migraciones / cambios de schema

`[RIGID]` `model.sync({ alter: true })` se permite **solo para cambios aditivos**: nueva tabla, nueva columna nullable sin default, nuevo índice. Cualquier otra cosa (rename, cambio de tipo, drop, agregar NOT NULL con datos existentes) requiere un archivo de migración explícito.

`[RIGID]` Las migraciones viven en `scripts/migrations/YYYY-MM-DD-<slug>.js` con `up(qi, sequelize)` y `down(qi, sequelize)`. Trackeadas en una tabla `_meta_migrations`.

`[RIGID]` Guardia de producción: cualquier script de sync o migración se rehúsa a correr cuando `NODE_ENV=production` a menos que se pase un `--force` explícito (o env `SYNC_FORCE=yes`). Imprime una advertencia incluso cuando se fuerza.

```js
// scripts/sync_audit.js
require('./_lib/guards').requireExplicitProdConfirm();
require('./_lib/sync')('sync_audit', ['AuditLog']);
```

### Validación de boot

`[RIGID]` La app crashea ruidosamente al boot si falta cualquier env var requerida. Sin `postgres://undefined:undefined@undefined`.

```js
// core/config/env.js
const REQUIRED = ['DB_USER', 'DB_PASSWORD', 'DB_HOST', 'DB_PORT', 'DB_DATABASE'];
const missing = REQUIRED.filter(k => !process.env[k]);
if (missing.length) {
    console.error(`Faltan env vars requeridas: ${missing.join(', ')}`);
    process.exit(1);
}
```

`[GUIDELINE]` Prefiere un solo `DATABASE_URL` sobre env vars por llave. Más fácil de rotar, juega bien con providers de Postgres manejados.

### Config de ORM grado producción

`[RIGID]` Opciones de Sequelize (o equivalente) en producción:

```js
new Sequelize(uri, {
    pool: { max: 20, min: 2, acquire: 30000, idle: 10000 },
    retry: { max: 3 },
    dialectOptions: process.env.DB_SSL === 'true' ? { ssl: { rejectUnauthorized: false } } : {},
    logging: process.env.SQL_LOG === 'true' ? console.log : false,
});
```

Ajusta `pool.max` al CPU/memoria de tu servidor. El punto es: no embarques defaults a producción.

## Ejemplos

### Mal: handler haciendo el trabajo del manager

```js
class CowHandler extends BaseHandler {
    async create(payload) {
        const cow = await this.model.create(payload);
        await models.AuditLog.create({ cowId: cow.id });   // escritura multi-modelo en handler
        return cow;
    }
}
```

### Bien: handler se mantiene delgado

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

## Excepciones

- **Servicios de solo lectura / capas OLAP**: los schemas pueden vivir en otra parte (ej. modelos dbt). Documenta.
- **Event sourcing / CQRS**: este estándar asume una DB relacional CRUD. Si tu proyecto es event-sourced, copia este doc y reescribe las secciones relevantes.

## Chequeo rápido

1. ¿Cada tabla tiene `id`, `created_at`, `updated_at`?
2. ¿Los timestamps son timezone-aware?
3. ¿Los seeders son idempotentes?
4. ¿`findOrCreate` está ausente de cualquier camino que pueda correr concurrentemente?
5. ¿La app crashea ruidosamente al boot cuando faltan env vars?
6. ¿Los cambios no-aditivos de schema están en `scripts/migrations/`, no en `alter: true`?

Seis síes → cumples.
