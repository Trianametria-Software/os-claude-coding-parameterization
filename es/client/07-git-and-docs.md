# 07. Workflow de Git y Documentación

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Igual que `core/07-git-and-docs.md`, más los bits específicos de frontend: changelog visible al usuario final, display de versión en el UI, higiene de dependencias.

## El estándar

### Branching, commits, PRs

Reglas idénticas al track backend. Ver `core/07-git-and-docs.md`. Resumen:

- `main` siempre es desplegable.
- Prefijos de branch: `feature/`, `fix/`, `refactor/`, `chore/`, `hotfix/`.
- Subject conventional-commit (`feat(dashboard): agregar gráfico funnel KPI`).
- Template de PR cubre: resumen, por qué, cambios, cómo testear, riesgo/rollback.

### Scopes de commit específicos del proyecto

`[GUIDELINE]` Usa el nombre de la carpeta de feature como scope:

```
feat(dashboard): agregar gráfico funnel KPI
fix(transfers): manejar dx2 vacío en lista pending
refactor(auth): extraer chequeo de expiración de token a useAuthExpiry
chore(deps): bump react-router a 7.11.1
```

`[GUIDELINE]` `release:` es un meta-scope para releases multi-feature:

```
release: dp1.4 — dashboard funnel + transfers DX
```

El body agrupa cambios por módulo:

```
release: dp1.4 — dashboard funnel + transfers DX

dashboard:
- nuevo gráfico funnel con desglose por etapa
- tarjetas KPI re-estilizadas

transfers:
- edición inline de DX1/DX2
- empty-state cuando no hay transferencias pending

fixes:
- la búsqueda de receptora ya no crashea en input vacío
```

### Versionado

`[CONTEXTUAL]` Dos esquemas comunes para SPAs:

**Esquema A — Versión de producto (`dp1.4`, `dp2.0`)**:
- Visible para usuarios en el footer de la app.
- Comunica progreso en términos de producto.
- Sube `Y` para releases visibles de feature, `X` para rediseños mayores.

**Esquema B — Versión calendario (`2026.05.04`)**:
- Siempre corresponde a una fecha de deploy.
- Fácil de mapear "qué estaba en vivo este día".

Elige uno, decláralo en `package.json`, muéstralo en algún lugar del UI.

### CHANGELOG (cara al usuario)

`[RIGID]` SPAs que tienen usuarios finales (no herramientas internas) mantienen un changelog cara-al-usuario accesible desde el UI (ej. un link de footer o un panel "Novedades").

`[GUIDELINE]` Ubicación recomendada: `src/features/footer/changelog.js` como un array JS, renderizado por un componente `<Changelog />`:

```js
// src/features/footer/changelog.js
export const CHANGELOG = [
    {
        version: 'dp1.4',
        date: '2026-05-05',
        notes: [
            { type: 'feature',     text: 'Nuevo gráfico funnel KPI en el dashboard' },
            { type: 'improvement', text: 'Búsqueda de receptora más rápida' },
            { type: 'fix',         text: 'DX2 vacío ya no rompe la lista pending' },
        ],
    },
    {
        version: 'dp1.3',
        date: '2026-04-22',
        notes: [
            { type: 'feature', text: 'Edición inline DX1/DX2 en transfers' },
        ],
    },
];
```

`[RIGID]` `type` es uno de:
- `feature` — funcionalidad nueva.
- `improvement` — mejora a funcionalidad existente.
- `fix` — bug fix.
- `breaking` — cambio breaking visible al usuario. Resalta prominentemente.

`[RIGID]` Las notas se escriben en **lenguaje de usuario final**, no de dev:

```
Mal:  "agregado pending.incoming.dx1 al payload KPI"
Bien: "Nuevas tarjetas en dashboard muestran transferencias para DX en la próxima semana"
```

`[GUIDELINE]` Las entradas nuevas van **al inicio** del array. Nunca reordenes entradas pasadas.

`[GUIDELINE]` Un commit que toca código Y changelog es un solo commit, no dos. La entrada del changelog viaja con el cambio.

### Proceso de release

`[GUIDELINE]` Checklist de release (un PR o un commit por release):

- [ ] Versión subida en `package.json`.
- [ ] Entrada del changelog agregada al inicio del array.
- [ ] Subject del commit matchea: `release: <versión> — <título corto>`.
- [ ] Opcional: tag pusheado (`git tag v1.4.0 && git push --tags`).
- [ ] Deploy.
- [ ] Smoke-test la app desplegada.

### README para SPAs

`[RIGID]` `README.md` responde:

1. Qué hace esta app (1-2 frases).
2. Stack (`React 19 + Vite 7 + react-router 7 + Material UI`).
3. Cómo correr localmente:
   ```bash
   npm install
   npm run dev
   ```
4. Cómo correr tests / lint.
5. Cómo buildear para producción.
6. Dónde vive la app desplegada (URL, ambientes).
7. Quién la mantiene.

### Disciplina de dependencias

`[RIGID]` Dependencias nuevas requieren justificación en la descripción del PR:
- Qué problema resuelve.
- Por qué ninguna herramienta existente encaja.
- Impacto en bundle size (usa [bundlephobia.com](https://bundlephobia.com)).
- Estado de mantenimiento (último release, issues abiertos).

`[RIGID]` Adiciones prohibidas sin justificación fuerte:
- Otro cliente HTTP (ya tienes uno).
- Otra librería de estado (tienes el provider por feature).
- Otra librería de toast (`react-hot-toast` o equivalente ya está).
- Otra librería de fechas (usa `Date` nativo y helpers chicos; solo Day.js si las necesidades de formato son pesadas).
- Otro framework CSS (tienes tus convenciones).

`[GUIDELINE]` Corre `npm outdated` trimestralmente. Sube dentro de una versión major libremente; bumps de versión major van en su propio PR con un pase de tests.

### Lockfile

`[RIGID]` `package-lock.json` (o `yarn.lock`, `pnpm-lock.yaml`) está commiteado. Nunca lo borres para "arreglar" un problema — eso solo esconde el problema.

### Registros de decisión

`[RIGID]` Las decisiones arquitectónicas que tomaron más de 5 minutos de discusión obtienen un ADR en `docs/decisions/NNN-<slug>.md`. Misma forma que el track backend. Ejemplos:

- `001-react-vs-vue.md`
- `002-no-redux.md`
- `003-plain-css.md`
- `004-session-cookies-not-localstorage.md`

Los devs futuros (y agentes) necesitan entender *por qué* no elegiste la opción más popular.

## Ejemplos

### Mal: changelog con dev-speak

```js
{ version: '1.4', notes: [
    { type: 'feature', text: 'refactoreado useTransferContext para exponer refetchAll' },
    { type: 'fix', text: 'arreglada referencia null en DxBadge.jsx:42' },
]}
```

Un usuario leyendo "Novedades" cerrará el panel. Nada de esto significa algo para ellos.

### Bien: el changelog le habla al usuario

```js
{ version: 'dp1.4', date: '2026-05-05', notes: [
    { type: 'feature', text: 'Nuevo gráfico funnel KPI en el dashboard' },
    { type: 'improvement', text: 'La lista de transferencias pending se refresca después de cada update de DX' },
    { type: 'fix', text: 'El badge de DX ya no se muestra en blanco cuando solo está seteado DX2' },
]}
```

## Excepciones

- **Herramientas solo internas** (sin usuarios finales): salta el changelog cara-al-usuario. Usa git log.
- **Librerías open-source**: sigue [Keep a Changelog](https://keepachangelog.com/) en la raíz del repo, no en el UI.

## Chequeo rápido

1. ¿El proyecto tiene un `CHANGELOG` (en código, JSON o `.md`) visible para usuarios?
2. ¿Cada entrada está escrita en lenguaje de usuario?
3. ¿Los subjects de commit están scoped por feature?
4. ¿La versión se sube en cada release visible al usuario?
5. ¿`package-lock.json` está commiteado?
6. ¿Las dependencias nuevas se justifican en su PR?

Seis síes → cumples.
