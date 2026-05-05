# 06. Operaciones

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend pensados para correr en producción.

## Propósito

Todo entre "el código funciona en mi laptop" y "el código sigue funcionando en producción los próximos dos años": despliegue, configuración, logging, backups, monitoreo, scripts, y la disciplina alrededor.

Este es el doc que los devs novatos saltan, lamentan haberlo saltado, y vuelven a leer después del primer incidente.

## El estándar

### Configuración

`[RIGID]` La configuración viene de variables de entorno. Valores hardcodeados específicos de ambiente (URLs, feature flags, puertos) están prohibidos.

`[RIGID]` `.env.example` está commiteado y lista cada variable con un placeholder, un comentario de una línea y (cuando aplica) un default:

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

`[GUIDELINE]` Agrupa variables por concern con headers de comentario (`# core`, `# database`, `# auth`).

### Logging

`[RIGID]` Usa un logger estructurado (output JSON en producción, pretty-print en dev). Ejemplos: `pino`, `winston`, `bunyan`, Python `structlog`.

`[RIGID]` Cada línea de log lleva:
- `level` (debug/info/warn/error)
- `time` (ISO 8601)
- `requestId` (cuando está en contexto de request)
- `msg` (legible humano)
- Contexto de dominio (`userId`, `farmId`, `cowId`, ...)

`[RIGID]` Los niveles de log significan:
| Nivel | Cuándo |
|-------|--------|
| `error` | Problema irrecuperable; humanos deberían mirar. Pagina al on-call si está configurado. |
| `warn` | Algo inesperado pero el sistema lo manejó. La tendencia importa. |
| `info` | Hitos de operación normal (boot, request completado, job terminado). |
| `debug` | Diagnóstico verboso. Off por default en producción. |

`[GUIDELINE]` Los logs no son el audit trail. El audit trail es una tabla en la base de datos (`audit_logs`) con schema estricto. Los logs se pueden perder; el audit no.

### Audit

`[CONTEXTUAL]` Proyectos que tocan dinero, salud, identidad, o algo regulado tienen una tabla `audit_logs`:

```
audit_logs(
  id, created_at, actor_id, action, resource_type, resource_id,
  ip, user_agent, request_id, payload jsonb, result varchar
)
```

`[GUIDELINE]` Retención de audit: mantén granular en vivo por uno o dos trimestres, luego archiva (JSONL + zstd) a almacenamiento de objetos a largo plazo y purga. Documenta la política en `docs/operations.md`.

### Backups

`[RIGID]` Cada proyecto en producción tiene backups automáticos de la base de datos. Mínimo:
1. **Backup lógico diario** (`pg_dump --format=custom` o equivalente).
2. **Almacenamiento off-site** (S3, R2, Backblaze, etc.). Snapshots del provider no son suficientes — desaparecen si la cuenta del provider se pierde.
3. **Retención**: 7 diarios + 4 semanales + 12 mensuales mínimo.
4. **Encriptación at rest** con una llave guardada separada del backup.
5. **Procedimiento de restore documentado** en `docs/runbooks/restore.md`, con comandos exactos.
6. **Restore probado al menos una vez por trimestre**. Backups no probados son una esperanza, no un backup.
7. **Monitoreo**: alerta si no hay backup en las últimas 36 horas.

### Scripts (`scripts/`)

`[RIGID]` Cada script de larga duración o destructivo acepta:

| Flag | Comportamiento |
|------|----------------|
| `--dry-run` | Preview de los cambios; no escribe nada. |
| `--force` | Override de la guardia de producción (solo para scripts conocidos). |
| `--verbose` | Output verboso, log SQL completo. |
| `--help` | Uso y ejemplos. |

`[RIGID]` Guardia de producción:

```js
// scripts/_lib/guards.js
function requireExplicitProdConfirm() {
    if (process.env.NODE_ENV !== 'production') return;
    if (process.env.SYNC_FORCE !== 'yes') {
        console.error('Rehusándose a correr en producción. Pasa SYNC_FORCE=yes para proceder.');
        process.exit(1);
    }
    console.warn('!! Corriendo en producción con SYNC_FORCE=yes !!');
}
```

`[RIGID]` Audit trail de runs de scripts: tablas `_meta_sync` y `_meta_migrations` capturan cada run (script, target, started_at, finished_at, status, host, git_sha).

`[GUIDELINE]` Cada script es un par verbo-feature: `sync_audit.js`, `seed_users.js`, `reconcile_balances.js`. Ningún script hace dos cosas.

### Health checks

`[RIGID]` Cada servicio expone:

```
GET /health        → 200 si el proceso está arriba
GET /health/ready  → 200 si las dependencias (db, cache, queues) son alcanzables
```

Liveness (`/health`) devuelve inmediato. Readiness (`/health/ready`) realmente pinguea la base de datos. Los load balancers usan el correcto para el propósito correcto.

### Shutdown gracioso

`[RIGID]` Ante `SIGTERM`, el servidor:
1. Deja de aceptar conexiones nuevas.
2. Drena requests en vuelo (con timeout, default 30s).
3. Cierra conexiones de base de datos / cola.
4. Sale 0.

```js
process.on('SIGTERM', async () => {
    server.close();
    await sequelize.close();
    process.exit(0);
});
```

Sin esto, los deploys causan 500s visibles al usuario.

### Despliegue

`[RIGID]` Los despliegues están documentados en `docs/deployment.md`:
- Cómo se produce el build.
- Dónde corre.
- Cómo se pueblan las variables de entorno.
- Cómo hacer rollback.

`[RIGID]` La rama `main` siempre es desplegable. CI fallando en `main` es un incidente P1.

`[CONTEXTUAL]` CI en cada PR corre como mínimo: install, parse-check, lint, tests. Review de PR requerida antes de merge. Branch protection en `main`.

### Observabilidad

`[GUIDELINE]` Proyectos en producción exponen métricas mínimas: tasa de requests, tasa de error, latencia p50/p95/p99. Herramientas: Prometheus + Grafana, Datadog, OpenTelemetry. Elige una por org y mantente.

`[GUIDELINE]` Los errores se agregan en un solo lugar (Sentry, Rollbar, GlitchTip). Cada excepción no atrapada en producción postea ahí con el request-id.

### Tiempo y timezone

`[RIGID]` El timezone del servidor (env var `TZ`) está seteado explícitamente al timezone primario de operaciones del proyecto (ej. `America/Bogota`). Documenta en `docs/deployment.md`. Default al timezone del equipo de desarrollo si no hay otra restricción.

`[RIGID]` Todas las columnas datetime de DB son timezone-aware (`TIMESTAMPTZ` en Postgres). La construcción de Date desde input de usuario va por un solo helper:

```js
// core/utils/date.js
function parseLocalDate(input) {
    // Trata "YYYY-MM-DD" como medianoche en TZ_DEFAULT, no UTC.
    // Trata ISO con offset normalmente.
}
```

Test: una fixture con fecha `"2026-03-10"` enviada a las 23:00 UTC debe persistir como `"2026-03-10"` en queries que filtran por fecha en hora local, sin importar el reloj del servidor.

## Ejemplos

### Bien: un boot grado producción

```js
// index.js
require('./core/config/env').validate();      // crashea si faltan vars requeridas
const app = require('./app');
const { sequelize } = require('./core/database');
const logger = require('./core/logger');

async function start() {
    await sequelize.authenticate();
    const port = process.env.PORT || 3000;
    const server = app.listen(port, () => logger.info({ port }, 'server up'));

    process.on('SIGTERM', async () => {
        logger.info('SIGTERM — drenando');
        server.close();
        await sequelize.close();
        process.exit(0);
    });
}

start().catch(err => {
    logger.error({ err }, 'boot falló');
    process.exit(1);
});
```

29 líneas, todas las cosas correctas: validación, logging estructurado, shutdown gracioso, crash ruidoso ante fallo de boot.

### Mal: boot silencioso, sin manejo de shutdown

```js
const app = require('./app');
app.listen(3000);   // espera lo mejor
```

## Excepciones

- **Herramientas internas usadas por ≤5 personas**: las reglas de backup y observabilidad pueden relajarse. Health checks y shutdown gracioso siguen aplicando.
- **APIs estáticas de solo lectura (ej. un feed RSS público)**: muchas reglas colapsan. Documenta la postura operacional real.
- **Serverless / FaaS**: el runtime es dueño del ciclo de boot/shutdown. Adapta las reglas: no hay `SIGTERM` que manejar, pero sí *hay* costo de cold-start a considerar.

## Chequeo rápido

1. ¿`.env.example` está completo y commiteado?
2. ¿Los logs son JSON estructurados con `requestId`?
3. ¿El servicio expone `/health` y `/health/ready`?
4. ¿Maneja `SIGTERM` graciosamente?
5. ¿Hay backups diarios automáticos, y has restaurado de uno en el último trimestre?
6. ¿Los scripts tienen `--dry-run` y guardia de producción?
7. ¿El timezone está seteado explícitamente y documentado?

Siete síes → puedes dormir tranquilo.
