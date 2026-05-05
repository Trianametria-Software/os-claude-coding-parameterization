# 05. Seguridad

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend.

## Propósito

La postura de seguridad mínima que cada proyecto backend sigue. Esto no es una auditoría exhaustiva — es el piso debajo del cual un servicio se considera roto.

Si un principiante lee solo un documento en este repo, este es el que previene los peores incidentes.

## El estándar

### Secretos

`[RIGID]` Los secretos nunca viven en código. Ni en source, ni en archivos de config, ni en imágenes Docker. Solo viven en:
- Variables de entorno cargadas al boot.
- Un secret store manejado (Vault, AWS Secrets Manager, Doppler, etc.).
- Un archivo encriptado desencriptado al desplegar.

`[RIGID]` Cada proyecto embarca un `.env.example` con **valores placeholder** para cada variable requerida. El `.env` real está gitignored.

`[RIGID]` Validación de boot: la app crashea ruidosamente al arranque si falta cualquier secreto requerido. Sin `undefined` propagándose a un connection string.

`[RIGID]` Archivos que matchean `*secret*`, `*credentials*`, `.env`, `.env.*` (excepto `.env.example`) están en `.gitignore`. Verifica con `git check-ignore .env`.

### Tokens de autenticación

`[RIGID]` Los JWTs (o cualquier token de sesión) llevan los **claims mínimos** necesarios para autorizar. No empaques el objeto user completo — fetchea data fresca por request.

`[RIGID]` La expiración del token está acotada. Defaults:
- Access token: 1–48 horas.
- Refresh token: 7–30 días.
- Service-to-service (long-lived): 90 días max, con rotación.

`[RIGID]` Almacenamiento de tokens en navegadores: **HttpOnly cookies**, no `localStorage`. `localStorage` es legible por cualquier dependencia comprometida o extensión de navegador; HttpOnly cookies no. El trade-off es CSRF, que es resoluble; tokens robados por XSS no.

```js
res.cookie('session', token, {
    httpOnly: true,
    secure: true,                  // requiere HTTPS
    sameSite: 'lax',               // 'strict' si no hay iframes de terceros
    maxAge: 48 * 60 * 60 * 1000,
});
```

La protección CSRF se vuelve obligatoria porque las cookies se auto-mandan. Elige uno:
- **Double-submit cookie**: el servidor setea una cookie `csrf_token` no-HttpOnly al login; el SPA la repite en `X-CSRF-Token` en mutaciones; el servidor compara.
- **SameSite=Strict + check de Origin en mutaciones**: más simple, ligeramente más débil.

`[CONTEXTUAL]` Clientes móviles/nativos sin almacenamiento de cookies pueden usar `Authorization: Bearer`. Documenta la separación de canales.

### Rotación del secreto JWT

`[RIGID]` Dos secretos de firma activos en todo momento: `JWT_SECRET_PRIMARY` y `JWT_SECRET_PREVIOUS`. Firma con primary; verifica contra cualquiera. Al rotar:
1. Genera nuevo secreto.
2. Mueve current primary → previous.
3. Setea nuevo como primary.

Tokens firmados antes de la rotación siguen verificándose contra `previous` hasta que expiren (max ~48h). Rota trimestralmente o ante sospecha de leak. Agrega un header `kid` (key id) a los JWTs para que el verificador elija el secreto correcto.

`[RIGID]` Cada proyecto documenta su procedimiento de rotación en `docs/security.md` y lo prueba al menos una vez al año.

### Logging y PII

`[RIGID]` El logger tiene una lista de redacción. Los campos sensibles se reemplazan con `[REDACTED]` antes de llegar a disco o a cualquier shipper de logs.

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

`[RIGID]` Agregar un nuevo campo sensible a un modelo dispara una actualización del logger **en el mismo PR**. El reviewer debería rechazar lo contrario.

`[GUIDELINE]` Evita loguear bodies completos de request en producción. Loguea el request-id, método, path, status, latencia. Si necesitas el body para debug, lógalo temporalmente detrás de un feature flag y remuévelo.

### Validación de input

`[RIGID]` Cada endpoint valida input en la frontera usando un schema (`Joi`, `Zod`, etc.) definido en `data/schemas/`. Las rutas nunca confían en `req.body` directo.

```js
router.post('/', async (req, res, next) => {
    const { error, value } = schemas.cow.create.validate(req.body);
    if (error) return res.status(400).json({ error: 'Datos inválidos', fields: error.details });
    try {
        const cow = await manager.create(value);
        res.status(201).json(cow);
    } catch (err) { next(err); }
});
```

`[RIGID]` La inyección SQL se previene **siempre** usando queries parametrizadas del ORM. Nunca concatenes input de usuario en un string SQL.

```js
// Mal — NO HACER
const cows = await sequelize.query(`SELECT * FROM cows WHERE name = '${req.query.q}'`);

// Bien
const cows = await sequelize.query(
    'SELECT * FROM cows WHERE name = :q',
    { replacements: { q: req.query.q } }
);
```

### Trust proxy

`[RIGID]` Detrás de un reverse proxy (nginx, Cloudflare, AWS ALB), `app.set('trust proxy', N)` matchea la topología de despliegue. El número está documentado en `docs/deployment.md`.

```js
// Detrás de 1 hop de proxy (nginx)
app.set('trust proxy', 1);
```

Sin esto, `req.ip` es la IP del proxy para cada request. Consecuencias: los rate limiters agrupan a todos en el mismo bucket; las reglas restringidas por IP se desactivan silenciosamente; los logs de auditoría registran la IP del proxy, no la del usuario.

### Autorización

`[RIGID]` Las decisiones de autorización viven en middleware (`middlewares/authz/`), no en handlers. El middleware lee al usuario, al recurso, y decide. Los handlers asumen que la request llegó legítimamente.

```js
router.post('/', requireDomain('cows:write'), async (req, res, next) => { ... });
```

`[CONTEXTUAL]` Modelo authz default: tabla de reglas joining users (o grupos) con recursos (o dominios). Los roles son bundles de conveniencia sobre reglas. Elige el modelo desde el inicio; documenta en `docs/security.md`.

`[GUIDELINE]` Las respuestas Forbid incluyen suficiente contexto para debuggear ("Forbidden: cows:write — no matching rule") pero no suficiente para enumerar (no reveles si el recurso existe).

### Llaves master / admin

`[RIGID]` `MASTER_ACCESS_KEY` (o cualquier llave "bypass everything") está **prohibida en producción**. La app crashea al boot si `NODE_ENV=production` y la llave está presente. Master access es conveniencia de desarrollo, no herramienta de producción.

`[RIGID]` Las cuentas de servicio internas (agentes ingest, cron jobs) autentican vía cuentas de usuario dedicadas con scope limitado, no llaves master.

### Rate limiting

`[CONTEXTUAL]` Endpoints públicos están rate-limited. Default: 100 requests/min por IP, 1000/min por usuario autenticado. Ajusta por ruta.

`[RIGID]` Endpoints de login y password-reset están rate-limited más agresivamente (5/min por IP) y monitoreados ante spikes.

### Dependencias

`[RIGID]` `npm audit` (o `pip-audit`, etc.) corre en CI. Vulnerabilidades críticas bloquean el merge.

`[GUIDELINE]` Lock file (`package-lock.json`, `poetry.lock`) está commiteado. Las dependencias directas están pineadas a una versión major (`^1.2.3`); las librerías críticas de seguridad están pineadas exacto.

`[GUIDELINE]` Dependencias nuevas requieren justificación en el PR: qué problema resuelve, por qué ninguna herramienta existente encaja, costo de bundle/runtime.

## Ejemplos

### Mal: secreto en código

```js
const jwt = require('jsonwebtoken');
const SECRET = 'my-super-secret-key-2024';   // NO HACER
function sign(payload) { return jwt.sign(payload, SECRET); }
```

### Bien: secreto desde env, validado al boot

```js
// core/config/env.js
if (!process.env.JWT_SECRET_PRIMARY) {
    console.error('Falta JWT_SECRET_PRIMARY');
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

## Excepciones

- **APIs públicas de solo lectura** (sin datos de usuario, sin escrituras): mucho de esto no aplica. Documenta el threat model en `docs/security.md` y salta las reglas que no encajen.
- **Ambientes demo / staging**: reglas relajadas permitidas, pero `NODE_ENV` debe reflejarlo y la URL no debería parecer producción.

## Chequeo rápido

1. ¿`.env` está en `.gitignore` y no en ningún commit?
2. ¿La app crashea al boot cuando falta un secreto requerido?
3. ¿El logger redacta campos sensibles?
4. ¿Cada endpoint valida input en la frontera?
5. ¿El procedimiento de rotación del JWT secret está documentado?
6. ¿`trust proxy` está seteado correctamente para tu topología?
7. ¿`MASTER_ACCESS_KEY` está ausente de tu config de producción?

Siete síes → estás en el piso. Encima del piso está el resto del trabajo de seguridad.
