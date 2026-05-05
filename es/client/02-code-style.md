# 02. Estilo de Código

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Nombrado, forma de archivos, y para qué sirve cada archivo. Hace que cualquier archivo en el codebase sea predecible al abrir.

## El estándar

### Propósito de archivo y exports

`[RIGID]` Cada archivo tiene un propósito, declarado por su ubicación y nombre.

| Patrón | Propósito | Default export |
|--------|-----------|----------------|
| `features/<f>/layouts/<nombre>.jsx` | Composición visual a nivel página para la feature. | El componente compuesto (el envuelto en providers). |
| `features/<f>/contexts/<nombre>.jsx` | Un provider + su hook. | (ninguno — exports nombrados: `<Name>Provider`, `use<Name>`) |
| `features/<f>/forms/<nombre>.jsx` | Un formulario o sub-bloque interactivo. | El componente. |
| `features/<f>/utils/<nombre>.js` | Helpers puros. | (solo exports nombrados) |
| `features/<f>/styles/<nombre>.css` | CSS scoped al feature. | n/a |
| `common/ui/<Nombre>.jsx` | Átomo UI reusable. | El componente. |
| `common/<concern>/<nombre>.js` | Helper JS reusable. | (exports nombrados) |
| `core/network/*` | El cliente HTTP y su hook. | n/a — déjalo quieto. |
| `pages/<area>/<nombre>.jsx` | Página delgada. | El componente página. |

`[RIGID]` Los default exports se reservan para **componentes**. Hooks, helpers, y módulos util usan exports nombrados. Mezclarlos en un archivo se permite solo cuando uno es el export principal obvio (el componente) y los otros son auxiliares.

### Nombrado

`[RIGID]`

| Identificador | Convención | Ejemplo |
|---------------|-----------|---------|
| Archivo de componente | `PascalCase.jsx` para `common/`; `kebab-case.jsx` para archivos de feature | `Button.jsx`; `dashboard.jsx` |
| Nombre de componente | `PascalCase` | `DashboardWrapper`, `KpiProvider` |
| Hook | `useXxx`, `camelCase` | `useKpi`, `useTransferCreate` |
| Función | `camelCase` | `formatDate`, `buildTimelineDataset` |
| Variable / state | `camelCase` | `farmIds`, `loading` |
| Constante de archivo | `UPPER_SNAKE` | `DEFAULT_LIMIT`, `DX_LABELS` |
| Clase CSS | `<feature-prefix>-<block>__<element>--<modifier>` (BEM-ish) | `db-card`, `db-card__title`, `db-card--active` |
| Event handler | `handleXxx` o `onXxx` | `handleSubmit`, `onSelect` |

`[RIGID]` Los nombres de hooks empiezan con `use`. ESLint te va a gritar igual; esto está acá para que los humanos no te griten.

`[GUIDELINE]` Componentes nombrados por **lo que son**, no **dónde se usan**: `KpiCard`, no `DashboardCard`. El último se pudre cuando lo reusas.

### Pareja Provider + hook

`[RIGID]` Cada provider exporta dos cosas del mismo archivo:

```jsx
// features/dashboard/contexts/kpi.jsx
const KpiContext = createContext(null);

export function KpiProvider({ children }) { ... }
export const useKpi = () => useContext(KpiContext);
```

El nombre del hook es `use<Name>`, sin sufijo `Context`. `useKpi`, no `useKpiContext`.

### Orden interno del archivo

`[RIGID]` Dentro de un archivo `.jsx`:

```
1. Imports — agrupados: React, libs externas, módulos internos
2. Constantes a nivel de archivo (UPPER_SNAKE)
3. Funciones helper (privadas)
4. Sub-componentes (usados solo acá)
5. Componente principal
6. (Para archivos de provider: createContext + Provider + hook)
```

`[RIGID]` Imports agrupados, línea en blanco entre grupos:

```jsx
import { useState, useEffect, useCallback } from 'react';

import { useNavigate } from 'react-router-dom';
import toast from 'react-hot-toast';

import { useBridge } from '../../../core/network/hook';
import { formatDate } from '../utils/format';
import './styles/dashboard.css';
```

### Forma del componente

`[GUIDELINE]` Solo componentes funcionales. Sin componentes de clase.

`[RIGID]` Las props se desestructuran en la firma, con defaults seguros:

```jsx
function TotalsRow({ items = [], loading = false }) { ... }
```

Esto protege contra undefined cuando un payload upstream cambia.

`[RIGID]` Listas con datos posiblemente faltantes usan una guardia:

```jsx
const safeItems = Array.isArray(items) ? items : [];
```

`[GUIDELINE]` `useState` + `useCallback` es suficiente. **Sin `useReducer`** a menos que la state machine tenga 4+ estados con transiciones no triviales. **Sin librerías de estado global** (Redux, Zustand, MobX) — el patrón de provider por feature de `03-state-management.md` lo cubre.

### Estilo asíncrono

`[RIGID]` `async/await`. Sin cadenas `.then()/.catch()` en código de negocio.

`[RIGID]` Todo HTTP pasa por `useBridge` (o la abstracción equivalente en tu proyecto). Sin `axios.get(...)` o `fetch(...)` directos en features.

```jsx
const { fetch } = useBridge();
const res = await fetch('GET', null, 'kpi/global');
if (res?.status === 'success') setData(res.data);
```

(Reglas completas de red en `04-network-layer.md`.)

### Comentarios

`[RIGID]` Solo el **por qué**, nunca el **qué**.

```jsx
// Mal — describe lo obvio
// Mapear vacas a sus ids
const ids = cows.map(c => c.id);

// Bien — explica lo no obvio
// Pre-fetcheamos ids para evitar el join de 100ms en el siguiente query
const ids = cows.map(c => c.id);
```

`[RIGID]` Sin JSX comentado en `main`. Usa el historial de git. El único patrón permitido es un TODO con link de seguimiento:

```jsx
// TODO(#142): reemplazar con el feed KPI en vivo cuando aterrice SSE
```

### Valores mágicos

`[RIGID]` Sin números / strings mágicos. Define constantes:

```jsx
// Mal
if (status === 2) { ... }

// Bien
const STATUS = { PENDING: 0, PREGNANT: 1, EMPTY: 2 };
if (status === STATUS.EMPTY) { ... }
```

`[GUIDELINE]` Constantes usadas en un archivo → arriba del archivo. Constantes usadas en toda la feature → `features/<f>/utils/constants.js`. Constantes usadas en todos lados → `common/constants/<dominio>.js`.

### TypeScript vs JavaScript

`[CONTEXTUAL]` Los ejemplos default en este doc son JS. Si tu proyecto es TS:
- Las props de componente son un `type`/`interface` explícito definido justo arriba del componente.
- Evita `any`. Usa `unknown` y narrow.
- Prefiere `type` para uniones e `interface` para formas de objeto.
- Imports de librerías sin tipos viven en `src/types/<lib>.d.ts`.

Si tu proyecto es JS:
- Documenta formas de payload no obvias con un bloque de comentario sobre el consumidor:

```jsx
/**
 * Forma del payload de KPIs (de GET /kpi/global):
 * {
 *   totals: { transfers: number, pregnancies: number },
 *   funnel: { stage: string, count: number }[],
 *   pending: { dx1: { count, items: [...] }, dx2: {...} }
 * }
 */
function DashboardWrapper() { ... }
```

## Ejemplos

### Mal: responsabilidades mezcladas, strings mágicos, sin provider

```jsx
export default function Dashboard() {
    const [data, setData] = useState();
    useEffect(() => {
        axios.get('/api/kpi').then(r => setData(r.data));
    }, []);
    return (
        <div>
            <h1>Status: {data?.status === 2 ? 'empty' : 'active'}</h1>
            {data?.items.map(i => <div>{i.name}</div>)}
        </div>
    );
}
```

Cinco bugs en ocho líneas: axios directo, 2 mágico, sin guardia Array.isArray, falta key prop, sin manejo de error.

### Bien: forma de feature respetada

```jsx
// features/dashboard/contexts/kpi.jsx
const KpiContext = createContext(null);

export function KpiProvider({ children }) {
    const { fetch } = useBridge();
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(false);

    const load = useCallback(async () => {
        setLoading(true);
        try {
            const res = await fetch('GET', null, 'kpi/global');
            if (res?.status === 'success') setData(res.data);
        } finally { setLoading(false); }
    }, [fetch]);

    useEffect(() => { load(); }, [load]);

    return (
        <KpiContext.Provider value={{ data, loading, refetch: load }}>
            {children}
        </KpiContext.Provider>
    );
}

export const useKpi = () => useContext(KpiContext);

// features/dashboard/layouts/dashboard.jsx
const STATUS = { PENDING: 0, PREGNANT: 1, EMPTY: 2 };

function TotalsRow({ items = [] }) {
    const safeItems = Array.isArray(items) ? items : [];
    return (
        <div className="db-totals">
            {safeItems.map(i => (
                <div key={i.id} className="db-totals__cell">{i.name}</div>
            ))}
        </div>
    );
}

function DashboardWrapper() {
    const { data, loading } = useKpi();
    if (loading) return <Spinner />;
    return <TotalsRow items={data?.totals} />;
}

export default function Dashboard() {
    return (
        <KpiProvider>
            <DashboardWrapper />
        </KpiProvider>
    );
}
```

## Excepciones

- **Prototipos one-off**: relájate. Las reglas se ganan su costo solo a escala.
- **Migrando un codebase existente**: aplica reglas a código nuevo; no refactorices código que funciona solo para cumplir.

## Chequeo rápido

1. ¿Cada archivo describe su propósito en una frase?
2. ¿Los nombres de hooks son `use*` y los de provider son `*Provider`?
3. ¿Los imports están agrupados (React → externos → internos)?
4. ¿Los componentes que renderizan listas están protegidos contra `items = undefined`?
5. ¿Las llamadas HTTP pasan por `useBridge`?
6. ¿Los códigos de status/dx se referencian por constantes nombradas, no números crudos?

Seis síes → cumples.
