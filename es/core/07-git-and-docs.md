# 07. Workflow de Git y Documentación

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos backend.

## Propósito

Cómo el código viaja de la cabeza del dev a la rama `main`, y qué se escribe para que humanos futuros (y agentes) entiendan decisiones que se ven sorprendentes en el diff.

Un buen historial de git se lee como un changelog. Un buen folder `docs/` responde "¿por qué esto es así?" sin que nadie tenga que preguntar.

## El estándar

### Ramas

`[RIGID]` `main` siempre es desplegable. Sin pushes directos; todos los cambios llegan vía PR.

`[RIGID]` Nombrado de ramas:

| Prefijo | Cuándo |
|---------|--------|
| `feature/<slug>` | Funcionalidad nueva. |
| `fix/<slug>` | Bug fix. |
| `refactor/<slug>` | Cambio de código sin cambio de comportamiento. |
| `chore/<slug>` | Tooling, config, deps, solo-docs. |
| `hotfix/<slug>` | Branchea de `main`, mergea de vuelta a `main` y a la branch de release activa. |

`[GUIDELINE]` Slug es corto, kebab-case, descriptivo: `feature/cow-transfer-history`, no `feature/new-stuff`.

`[GUIDELINE]` Vida de branch: bajo una semana. Si una branch lleva más viva, o mergea lo hecho o pártela.

### Mensajes de commit

`[RIGID]` Header estilo conventional-commits:

```
<type>(<scope>?): <subject>

<body>

<footer>
```

Tipos: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `build`, `ci`, `revert`.

Subject:
- Imperativo (`add`, no `added`).
- Sin punto final.
- Bajo 70 caracteres.

`[GUIDELINE]` El body explica **por qué**. El diff ya muestra qué.

```
fix(transfers): prevent rebase from orphaning embryos with active transfers

ClivageManager.rebaseFromPayload estaba borrando embriones antes de
chequear si alguna Transfer apuntaba a ellos. Resultado: transferencias
huérfanas (status, dx1, dx2 intactos, pero embryo_id apuntando a una
fila borrada).

Ahora el rebase falla con 409 si algún embrión en scope tiene una
transferencia activa. Las huérfanas existentes se detectan vía
GET /aws/quality/embryos/orphan-transfers.

Cierra #142.
```

`[GUIDELINE]` Un cambio lógico por commit. Un PR puede tener muchos commits, pero cada commit debería pasar tests por sí solo.

### Pull requests

`[RIGID]` Cada PR tiene:
- Un título siguiendo el mismo estilo conventional-commit que los commits.
- Una descripción con: qué cambió, por qué, cómo testear, screenshots si UI.
- Al menos un review aprobando antes del merge (relaja para proyectos solos, pero un pase de auto-review después de pushear es obligatorio).

`[GUIDELINE]` Template de PR:

```markdown
## Resumen
<un párrafo>

## Por qué
<el caso real que disparó esto; link al issue/incidente>

## Cambios
- <lista bullet de cambios significativos>

## Cómo testear
- [ ] <paso 1>
- [ ] <paso 2>

## Riesgo / rollback
<qué pasa si esto está mal; cómo hacer rollback>
```

`[RIGID]` Los PRs que tocan un estándar documentado también tocan `docs/decisions/` si el cambio es no-trivial. Ver "Registros de decisión" abajo.

### Versionado

`[CONTEXTUAL]` Los servicios backend usan **versionado calendario** (`2026.05.04`) o **semver** (`1.4.2`):
- Calendario: la mayoría de proyectos. Más fácil de razonar; "esta es la versión del 4 de mayo".
- Semver: librerías, APIs públicas con consumidores que pagan.

Elige uno y mantente.

`[GUIDELINE]` `package.json` `version` se sube en cada merge a `main` que envía cambios visibles al usuario. Refactors internos no necesitan bump.

### Tags y releases

`[GUIDELINE]` Tagea cada deploy de producción: `git tag v2026.05.04` (o `v1.4.2`). Los tags son baratos; no tener un tag en un post-mortem es caro.

### Documentación

`[RIGID]` Cada proyecto tiene estos docs como mínimo:

```
README.md                  ← qué es esto, cómo lo corro, quién es dueño
CLAUDE.md                  ← notas específicas del agente
docs/
├── architecture.md        ← forma y decisiones de alto nivel
├── deployment.md          ← cómo llega a producción
├── runbooks/              ← procedimientos operacionales
│   ├── restore.md
│   ├── rotate-jwt.md
│   └── ...
├── decisions/             ← registros de decisión arquitectónica (ADRs)
│   ├── 001-postgres.md
│   ├── 002-jwt-cookies.md
│   └── ...
└── api/                   ← detalles del contrato de API (si no es auto-generado)
```

`[RIGID]` `README.md` responde, en este orden:
1. Qué es este proyecto.
2. Stack y dependencias mayores.
3. Cómo correrlo localmente (`npm install && npm run dev`).
4. Cómo correr tests.
5. Cómo desplegarlo (o un link a `docs/deployment.md`).
6. Quién lo mantiene.

`[GUIDELINE]` Mantén `README.md` bajo 200 líneas. Cualquier cosa más larga va a `docs/`.

### Registros de decisión (`docs/decisions/`)

`[RIGID]` Cada decisión arquitectónica que tomó más de 5 minutos de discusión se registra como ADR. Formato:

```markdown
# 001. Usar Postgres como base de datos primaria

Fecha: 2026-05-04
Estado: Aceptado

## Contexto
Qué estábamos tratando de decidir; qué alternativas existían.

## Decisión
Qué elegimos.

## Consecuencias
Qué habilita esto. Qué cierra. Qué lamentaremos en 2 años si lo cambiamos.
```

`[RIGID]` Los ADRs son append-only. Para cambiar una decisión, escribe un ADR nuevo que referencie y reemplace al viejo (`Estado: Reemplazado por 014`).

`[GUIDELINE]` Numeración: `NNN-kebab-slug.md` empezando en `001`. Padding a 3 dígitos los mantiene ordenados para siempre.

### Comentarios en código como superficie de docs

(Ver `02-code-style.md` para la regla completa.) Los comentarios se reservan para **por qué**, no **qué**. Si te encuentras escribiendo un comentario largo, pregunta si el hogar correcto es un ADR o un runbook.

### CHANGELOG

`[CONTEXTUAL]` Productos visibles al usuario (dashboards, CLIs con usuarios finales) mantienen un `CHANGELOG.md`. Servicios internos usualmente no — el git log es el changelog.

`[GUIDELINE]` Formato: [Keep a Changelog](https://keepachangelog.com/) con secciones `Added`, `Changed`, `Fixed`, `Deprecated`, `Removed`, `Security`.

### Issue tracker

`[GUIDELINE]` Cada bug fix referencia un issue (`Cierra #123`). Ayuda a cross-link incidentes con fixes años después.

`[GUIDELINE]` Los issues se escriben en lenguaje de impacto al usuario ("X está roto cuando Y"), no de implementación ("el módulo foo necesita un bar"). La implementación va en el PR.

## Ejemplos

### Bien: un PR limpio

**Branch**: `fix/orphan-transfers`

**Commits**:
1. `fix(transfers): prevent rebase from orphaning embryos with active transfers`
2. `feat(quality): add /aws/quality/embryos/orphan-transfers endpoint`
3. `test(transfers): cover rebase guard against active transfers`
4. `docs(decisions): add ADR-014 for embryo lifecycle invariants`

**Título de PR**: `fix(transfers): prevent embryo orphaning during rebase`

**Cuerpo del PR**:
```
## Resumen
Agrega una guardia en ClivageManager.rebaseFromPayload que falla con 409
cuando algún embrión en scope tiene una Transfer activa. Agrega un
endpoint diagnóstico para detectar huérfanas existentes.

## Por qué
Incidente de producción #142: 58 transfers terminaron con embryo_id
inexistente, rompiendo la vista de timeline histórica.

## Cambios
- Manager: pre-check de transfers activas antes del delete-recreate.
- Nueva ruta: GET /aws/quality/embryos/orphan-transfers.
- Test: 4 casos cubriendo la nueva guardia.
- ADR-014: invariantes del ciclo de vida del embrión.

## Cómo testear
- [ ] POST un rebase que orfanizaría una transfer → 409.
- [ ] POST un rebase que no → 200.
- [ ] GET /aws/quality/embryos/orphan-transfers → lista de huérfanas existentes.

## Riesgo / rollback
Riesgo: un rebase legítimo podría ser bloqueado. Mitigación: el ADR
documenta el camino de override. Rollback: revierte este commit; la
detección de huérfanas sigue siendo usable.
```

### Mal: commit opaco, sin contexto

```
update stuff
```

En seis meses, el dev que necesite entender este commit no tiene opción más que leer el diff línea por línea y adivinar.

## Excepciones

- **Prototipos solos** (el dev es el único consumidor): salta el requisito de PR review; mantén la disciplina del mensaje de commit.
- **Branches de spike**: commits desordenados permitidos, pero rebase o squash antes de mergear a `main`.

## Chequeo rápido

1. ¿`main` siempre es desplegable?
2. ¿Cada mensaje de commit empieza con un type y un subject imperativo?
3. ¿El proyecto tiene un `README` que responde las seis preguntas?
4. ¿El proyecto tiene `docs/decisions/` con al menos un ADR?
5. ¿Los runbooks de restore y rotación de credenciales están escritos?

Cinco síes → tu yo futuro le agradecerá a tu yo presente.
