# 01. Estructura del Proyecto

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend.

## Propósito

Dónde vive cada tipo de código, de qué es responsable cada capa, y cómo las capas pueden hablarse. Equivócate aquí y el codebase se pudre por dentro; acertarlo y la mayoría de las otras reglas se aplican solas.

Si un dev junior abre una carpeta, debería poder predecir lo que hay dentro sin leer una línea de código.

## El estándar

### Topología de carpetas

`[RIGID]` Todo proyecto tiene estas carpetas top-level. Los nombres importan; no los renombres para "hacerlos más claros" — la uniformidad entre proyectos es el punto.

```
project_root/
├── core/              Infraestructura sin estado: config, logger, db client, cache.
│                      No sabe nada de tu dominio.
├── data/              Schemas, modelos, seeders, esqueletos de payload.
│   ├── models/        Definiciones de tablas de base de datos.
│   ├── schemas/       Validadores de input (Joi, Zod, etc.).
│   ├── seeders/       Datos iniciales / de referencia.
│   └── packages/      Clases DTO simples llenadas por assemblers.
├── services/          Lógica de negocio. Donde vive el valor del proyecto.
│   ├── handlers/      CRUD delgado sobre un solo modelo.
│   ├── managers/      Escrituras transaccionales multi-modelo.
│   ├── assemblers/    Constructores de payload multi-modelo de solo lectura.
│   └── <dominio>/     Helpers de dominio (auth, billing, ingest, ...).
├── routes/            Frontera HTTP. Delgada. Un archivo por recurso.
├── middlewares/       Concerns transversales HTTP (uno por archivo).
├── scripts/           Utilidades CLI (sync, seed, reconcile, migrate).
├── storage/           Gitignored. Almacenamiento de archivos, logs, artefactos runtime.
├── docs/              Arquitectura, reglas de negocio, registros de decisión.
│   └── decisions/     Un archivo por decisión arquitectónica.
├── .claude/           Config específica del agente (commiteada).
├── .tts/              Estos estándares (gitignored o vendoreados).
├── app.js             Setup del framework HTTP. Monta routes, middlewares.
├── index.js           Entry del proceso. Carga caches, arranca el servidor.
├── package.json
├── README.md
├── CLAUDE.md          Notas específicas del proyecto para el agente.
└── .env.example
```

`[CONTEXTUAL]` El framework, ORM y runtime son decisiones del proyecto. Express + Sequelize + Postgres es el default. FastAPI + SQLAlchemy + Postgres, o Spring + JPA, etc., son válidos — la **forma** de la topología es lo `[RIGID]`, la tecnología es `[CONTEXTUAL]`.

`[GUIDELINE]` `index.js` debería ser pequeño — bajo 30 líneas. Su único trabajo es crashear ruidosamente en un mal arranque. Todo el setup real vive en `app.js`.

### Responsabilidades por capa

`[RIGID]` Cada capa tiene una sola responsabilidad nombrada. Ninguna capa toma prestado el trabajo de otra.

| Capa | Responsable de | Le está prohibido |
|------|----------------|-------------------|
| **routes** | Solo request/response HTTP. Lee `req`, valida URL params, delega, formatea respuesta. | Tocar la base de datos. Más de ~10 líneas de lógica. |
| **handlers** | CRUD delgado sobre **un** modelo. | Escrituras multi-modelo. Reglas de negocio. Side effects más allá de su modelo. |
| **managers** | Escrituras transaccionales multi-modelo. Es dueño de la transacción. Hace rollback ante cualquier falla. | Concerns HTTP. Saber de `req`/`res`. Operaciones de solo lectura. |
| **assemblers** | Construcción de payload de solo lectura sobre múltiples modelos. Joins en memoria, da forma al resultado. | Mutaciones. Tirar excepción ante datos faltantes — devuelve `null`/vacío. |
| **packages** | Clases DTO simples que definen la forma de un payload ensamblado. | Leer de la base de datos. Validación. Lógica. |
| **models** | Definición de schema (columnas, índices, asociaciones). | Métodos que contienen reglas de negocio. Llamar a otras capas. |
| **core/** | Infraestructura sin estado: config, logger, db client, primitivas de seguridad. | Importar desde `data/`, `services/`, o `routes/`. |
| **middlewares/** | Un concern transversal por archivo: auth, error envelope, rate limit. | Lógica de dominio. |
| **services/<dominio>/** | Helpers de dominio que no encajan en handler/manager/assembler. | Volverse un basurero. Cada subcarpeta necesita un README de una línea. |

### Reglas de comunicación entre capas

`[RIGID]` Dirección permitida de imports:

```
routes      → handlers, managers, assemblers, services/*
handlers    → models, core/*
managers    → handlers, assemblers, models, core/*, services/*
assemblers  → models, data/packages/*, core/*
core/*      → core/* (solo hermanos)
middlewares → core/*, services/* (solo cuando realmente se necesita)
data/*      → (nada — puro declarativo)
```

`[RIGID]` Prohibidos:

- `routes → models` (salta la capa que es dueña de la lógica de negocio).
- `core/* → services/*` (invertiría la dependencia).
- `handlers → managers` (invertiría la orquestación).
- Dos `services/<dominio>/` hermanos importándose entre sí (crea acoplamiento oculto).

Si te encuentras queriendo uno de estos, detente y reorganiza. Usualmente la respuesta es "extrae un helper a `core/`" o "el manager debería llamar a ambos".

## Ejemplos

### Mal: lógica de negocio en routes

```js
// routes/cows.js — NO HACER
router.post('/', async (req, res) => {
    const cow = await models.Cow.create(req.body);
    await models.AuditLog.create({ action: 'cow.create', cowId: cow.id });
    if (req.body.notifyOwner) await sendEmail(cow.owner);
    res.status(201).json(cow);
});
```

La ruta sabe del modelo, del audit log, y de side effects de email. Tres responsabilidades en un lugar. No testeable, no reusable, no auditable.

### Bien: cada capa hace su trabajo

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

Ruta de 5 líneas. El manager es dueño de la transacción, los side effects, y la orquestación. El email se encola, no se espera — un fallo del email no hace rollback de la creación de la vaca.

## Excepciones

- **Proyectos microframework / function-as-a-service** (un endpoint, un archivo): la topología colapsa. Documenta en `CLAUDE.md` para que los contribuidores sepan.
- **Proyectos legacy en migración**: la regla aplica a código nuevo; el código existente puede quedarse hasta que se toque.
- **Servicios de solo lectura** (ej. una API pública de métricas de salud) pueden no necesitar `managers/` para nada.

## Chequeo rápido

Antes de abrir un PR, pregúntate:

1. ¿Un dev nuevo podría adivinar dónde va cada archivo nuevo sin preguntar?
2. ¿Algún archivo de rutas tiene más de ~10 líneas por handler?
3. ¿Algún archivo en `core/` importa desde `services/` o `data/models/`?

Tres "sí/no/no" → cumples.
