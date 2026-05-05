# 02. Code Style

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

Naming, file shape, and what each file is for. Makes any file in the codebase predictable to open.

## The standard

### File purpose & exports

`[RIGID]` Each file has one purpose, declared by its location and name.

| Pattern | Purpose | Default export |
|---------|---------|----------------|
| `features/<f>/layouts/<name>.jsx` | A page-level visual composition for the feature. | The composed component (the one wrapped in providers). |
| `features/<f>/contexts/<name>.jsx` | A provider + its hook. | (none — named exports: `<Name>Provider`, `use<Name>`) |
| `features/<f>/forms/<name>.jsx` | A form or interactive sub-block. | The component. |
| `features/<f>/utils/<name>.js` | Pure helpers. | (named exports only) |
| `features/<f>/styles/<name>.css` | Feature-scoped CSS. | n/a |
| `common/ui/<Name>.jsx` | Reusable UI atom. | The component. |
| `common/<concern>/<name>.js` | Reusable JS helper. | (named exports) |
| `core/network/*` | The HTTP client and its hook. | n/a — leave it alone. |
| `pages/<area>/<name>.jsx` | Thin page. | The page component. |

`[RIGID]` Default exports are reserved for **components**. Hooks, helpers, and utility modules use named exports. Mixing them in one file is allowed only when one is the obvious main export (the component) and the others are auxiliary.

### Naming

`[RIGID]`

| Identifier | Convention | Example |
|------------|-----------|---------|
| Component file | `PascalCase.jsx` for `common/`; `kebab-case.jsx` for feature files | `Button.jsx`; `dashboard.jsx` |
| Component name | `PascalCase` | `DashboardWrapper`, `KpiProvider` |
| Hook | `useXxx`, `camelCase` | `useKpi`, `useTransferCreate` |
| Function | `camelCase` | `formatDate`, `buildTimelineDataset` |
| Variable / state | `camelCase` | `farmIds`, `loading` |
| File-level constant | `UPPER_SNAKE` | `DEFAULT_LIMIT`, `DX_LABELS` |
| CSS class | `<feature-prefix>-<block>__<element>--<modifier>` (BEM-ish) | `db-card`, `db-card__title`, `db-card--active` |
| Event handler | `handleXxx` or `onXxx` | `handleSubmit`, `onSelect` |

`[RIGID]` Hook names start with `use`. ESLint will yell anyway; this is here so humans don't get yelled at.

`[GUIDELINE]` Components named after **what they are**, not **where they're used**: `KpiCard`, not `DashboardCard`. The latter rots when you reuse it.

### Provider + hook pairing

`[RIGID]` Every provider exports two things from the same file:

```jsx
// features/dashboard/contexts/kpi.jsx
const KpiContext = createContext(null);

export function KpiProvider({ children }) { ... }
export const useKpi = () => useContext(KpiContext);
```

The hook name is `use<Name>`, with no `Context` suffix. `useKpi`, not `useKpiContext`.

### File internal order

`[RIGID]` Inside a `.jsx` file:

```
1. Imports — grouped: React, external libs, internal modules
2. File-level constants (UPPER_SNAKE)
3. Helper functions (private)
4. Sub-components (used only here)
5. Main component
6. (For provider files: createContext + Provider + hook)
```

`[RIGID]` Imports grouped, blank line between groups:

```jsx
import { useState, useEffect, useCallback } from 'react';

import { useNavigate } from 'react-router-dom';
import toast from 'react-hot-toast';

import { useBridge } from '../../../core/network/hook';
import { formatDate } from '../utils/format';
import './styles/dashboard.css';
```

### Component shape

`[GUIDELINE]` Functional components only. No class components.

`[RIGID]` Props are destructured in the signature, with safe defaults:

```jsx
function TotalsRow({ items = [], loading = false }) { ... }
```

This protects against undefined when an upstream payload changes.

`[RIGID]` Lists with possibly-missing data use a guard:

```jsx
const safeItems = Array.isArray(items) ? items : [];
```

`[GUIDELINE]` `useState` + `useCallback` is enough. **No `useReducer`** unless the state machine has 4+ states with non-trivial transitions. **No global state libraries** (Redux, Zustand, MobX) — the per-feature provider pattern from `03-state-management.md` covers it.

### Async style

`[RIGID]` `async/await`. No `.then()/.catch()` chains in business code.

`[RIGID]` All HTTP goes through `useBridge` (or the equivalent abstraction in your project). No `axios.get(...)` or `fetch(...)` directly in features.

```jsx
const { fetch } = useBridge();
const res = await fetch('GET', null, 'kpi/global');
if (res?.status === 'success') setData(res.data);
```

(Full network rules in `04-network-layer.md`.)

### Comments

`[RIGID]` Only the **why**, never the **what**.

```jsx
// Bad — describes the obvious
// Map cows to their ids
const ids = cows.map(c => c.id);

// Good — explains the non-obvious
// We pre-fetch ids to avoid the 100ms join in the next query
const ids = cows.map(c => c.id);
```

`[RIGID]` No commented-out JSX in `main`. Use git history. The only allowed pattern is a TODO with a tracking link:

```jsx
// TODO(#142): replace with the live KPI feed once SSE lands
```

### Magic values

`[RIGID]` No magic numbers / strings. Define constants:

```jsx
// Bad
if (status === 2) { ... }

// Good
const STATUS = { PENDING: 0, PREGNANT: 1, EMPTY: 2 };
if (status === STATUS.EMPTY) { ... }
```

`[GUIDELINE]` Constants used in one file → top of that file. Constants used across the feature → `features/<f>/utils/constants.js`. Constants used everywhere → `common/constants/<domain>.js`.

### TypeScript vs JavaScript

`[CONTEXTUAL]` The default examples in this doc are JS. If your project is TS:
- Component props are an explicit `type`/`interface` defined just above the component.
- Avoid `any`. Use `unknown` and narrow.
- Prefer `type` for unions and `interface` for object shapes.
- Imports from libraries that lack types live in `src/types/<lib>.d.ts`.

If your project is JS:
- Document non-obvious payload shapes with a comment block above the consumer:

```jsx
/**
 * KPIs payload shape (from GET /kpi/global):
 * {
 *   totals: { transfers: number, pregnancies: number },
 *   funnel: { stage: string, count: number }[],
 *   pending: { dx1: { count, items: [...] }, dx2: {...} }
 * }
 */
function DashboardWrapper() { ... }
```

## Examples

### Bad: mixed responsibilities, magic strings, no provider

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

Five bugs in eight lines: direct axios, magic 2, no Array.isArray guard, missing key prop, no error handling.

### Good: feature shape respected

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

## Exceptions

- **One-off prototypes**: relax. The rules earn their cost only at scale.
- **Migrating an existing codebase**: apply rules to new code; don't refactor working code just to comply.

## Quick check

1. Does each file describe its purpose in one sentence?
2. Are hook names `use*` and provider names `*Provider`?
3. Are imports grouped (React → external → internal)?
4. Are list-rendering components guarded against `items = undefined`?
5. Are HTTP calls going through `useBridge`?
6. Are status/dx codes referenced by named constants, not raw numbers?

Six yeses → you're compliant.
