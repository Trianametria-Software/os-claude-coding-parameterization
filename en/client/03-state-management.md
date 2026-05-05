# 03. State Management

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

When to use local state, when to lift to a context, where data fetching belongs, and which state libraries to **not** install. State management is the single most over-engineered area of frontend codebases. The default position is: **less is more**.

## The standard

### The hierarchy

`[RIGID]` Pick the **lowest** level of state that solves the problem:

1. **Local component state** (`useState`) — for UI-only state owned by one component: a toggle, a hover, a search input.
2. **Lifted to nearest common parent** — when two siblings need to share state.
3. **Feature provider** (`createContext`) — when state is shared across a feature's layout, forms, and contexts.
4. **App-wide provider** (in `core/`) — auth, theme, toaster. Things every feature needs.
5. **External state library** (Redux, Zustand, …) — almost never. Document why if you reach this level.

`[RIGID]` Skipping a level needs a reason. If you put auth in a Zustand store on day one, you've already over-engineered.

### Local state

`[RIGID]` `useState` is the default. `useReducer` only when there are 4+ states with non-trivial transitions and the reducer makes the transitions clearer than `useState` would.

```jsx
// Good — simple state, useState is enough
const [open, setOpen] = useState(false);

// Bad — useReducer for a boolean
const [state, dispatch] = useReducer(toggleReducer, { open: false });
```

`[GUIDELINE]` Local state that mirrors a derived value is a smell. Compute it during render or memoize:

```jsx
// Bad
const [filteredItems, setFilteredItems] = useState([]);
useEffect(() => { setFilteredItems(items.filter(i => i.active)); }, [items]);

// Good
const filteredItems = useMemo(() => items.filter(i => i.active), [items]);
```

### Feature providers — the canonical pattern

`[RIGID]` One provider per **domain concept** within a feature. A feature can have multiple providers (e.g., `KpiProvider`, `OPUSessionProvider`).

`[RIGID]` Provider template:

```jsx
// features/<f>/contexts/<name>.jsx
import { createContext, useCallback, useContext, useEffect, useState } from 'react';
import toast from 'react-hot-toast';

import { useBridge } from '../../../core/network/hook';

const FooContext = createContext(null);

export function FooProvider({ children }) {
    const { fetch } = useBridge();
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(false);

    const load = useCallback(async (args) => {
        setLoading(true);
        try {
            const res = await fetch('GET', null, `foo/${args}`);
            if (res?.status === 'success') setData(res.data);
        } finally { setLoading(false); }
    }, [fetch]);

    useEffect(() => { load(); }, [load]);

    const save = useCallback(async (payload) => {
        const toastId = toast.loading('Saving...');
        try {
            const res = await fetch('POST', null, 'foo', payload);
            if (res?.status === 'success') {
                toast.success('Saved', { id: toastId });
                await load();
                return res.data;
            }
            toast.error(res?.error || 'Failed', { id: toastId });
        } catch (err) {
            toast.error('Network error', { id: toastId });
            throw err;
        }
    }, [fetch, load]);

    return (
        <FooContext.Provider value={{ data, loading, refetch: load, save }}>
            {children}
        </FooContext.Provider>
    );
}

export const useFoo = () => useContext(FooContext);
```

### What providers expose

`[RIGID]` Providers expose **named actions**, not raw setters when there's logic involved.

```jsx
// Bad — the consumer has to know the right way to call setData
return <Ctx.Provider value={{ data, setData }}>{children}</Ctx.Provider>;

// Good — the consumer calls a verb
return <Ctx.Provider value={{ data, save, refetch }}>{children}</Ctx.Provider>;
```

`[RIGID]` Provider actions that perform mutations handle their own toast feedback (`loading → success/error` with shared `toastId`). The component calling `save()` shouldn't have to manage that lifecycle.

`[GUIDELINE]` Common shape of the value object:
```js
{
    data,                  // current state
    loading,               // boolean
    error,                 // last error (optional)
    refetch,               // re-trigger load
    <verb>,                // mutations: save, create, update, delete
}
```

### Where the provider mounts

`[RIGID]` The provider wraps the layout component, **not** the page:

```jsx
// features/dashboard/layouts/dashboard.jsx
export default function Dashboard() {
    return (
        <KpiProvider>
            <DashboardWrapper />
        </KpiProvider>
    );
}

// pages/admin/dashboard.jsx — page stays thin
export default function DashboardPage() {
    return <><Header /><Dashboard /></>;
}
```

This keeps page files free of feature-specific knowledge.

### Multiple providers in one feature

`[RIGID]` Compose providers in the layout, not in the page:

```jsx
export default function Dashboard() {
    return (
        <OPUSessionProvider>
            <KpiProvider>
                <DashboardWrapper />
            </KpiProvider>
        </OPUSessionProvider>
    );
}
```

`[GUIDELINE]` Order matters: outer providers don't depend on inner ones. If `KpiProvider` needs `OPUSessionProvider`'s data, mount `OPUSession` first (outer).

### Cross-feature state

`[RIGID]` If two unrelated features need the same state, the state lives in `core/`, not in either feature.

Examples of legitimate `core/` providers:
- `AuthProvider` (current user, permissions).
- `ToasterProvider` (or just mount `<Toaster />` from `react-hot-toast` once).
- `ThemeProvider` (light/dark).
- `FeatureFlagProvider`.

Examples that should **not** be in `core/`:
- `CowProvider` — domain-specific, lives in `features/cows/`.
- `DashboardKpiProvider` — feature-specific.

### Async data lifecycle

`[RIGID]` Every async load follows this lifecycle:

```jsx
const [data, setData] = useState(null);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

const load = useCallback(async () => {
    setLoading(true);
    setError(null);
    try {
        const res = await fetch('GET', null, 'foo');
        if (res?.status === 'success') setData(res.data);
        else setError(res?.error || 'Unknown error');
    } catch (err) {
        setError(err.message);
    } finally {
        setLoading(false);
    }
}, [fetch]);
```

`[GUIDELINE]` Consumers render the three states explicitly:

```jsx
function FooView() {
    const { data, loading, error } = useFoo();
    if (loading) return <Spinner />;
    if (error) return <ErrorBanner message={error} />;
    if (!data) return null;
    return <RealView data={data} />;
}
```

### Things to NOT do

`[RIGID]` Don't install Redux, MobX, Zustand, Jotai, Recoil, or any state library "just in case". The bar is: a real, demonstrable problem the per-feature provider pattern can't solve.

`[RIGID]` Don't put domain state in `localStorage` / `sessionStorage` for "performance". Cache invalidation is a hard problem you don't need.

`[GUIDELINE]` Don't introduce React Query / SWR / TanStack Query unless your project has at least 10 features fetching data. Below that scale the per-feature provider is simpler. Above it, switch as a deliberate refactor.

`[GUIDELINE]` Don't make the provider value an unstable object every render:

```jsx
// Bad — value is a new object every render → all consumers re-render
return <Ctx.Provider value={{ data, load }}>{children}</Ctx.Provider>;
// (Acceptable for small consumer trees; flag for large ones.)

// Better when the tree is large
const value = useMemo(() => ({ data, load }), [data, load]);
return <Ctx.Provider value={value}>{children}</Ctx.Provider>;
```

## Examples

### Bad: state library for a single boolean

```jsx
// store.js
import { create } from 'zustand';
export const useUiStore = create(set => ({
    sidebarOpen: false,
    toggleSidebar: () => set(s => ({ sidebarOpen: !s.sidebarOpen })),
}));

// Sidebar.jsx
const { sidebarOpen, toggleSidebar } = useUiStore();
```

The whole library is overkill for a UI toggle. `useState` is one line.

### Good: progressive escalation

```jsx
// Step 1: useState in the component that owns the toggle
const [open, setOpen] = useState(false);

// Step 2: lift to parent when two siblings need it
function Layout() {
    const [open, setOpen] = useState(false);
    return <><Sidebar open={open} /><Toggle onClick={() => setOpen(!open)} /></>;
}

// Step 3: feature context when layout grows
function Layout() {
    return (
        <UiProvider>
            <Sidebar />
            <Toggle />
            <Content />
        </UiProvider>
    );
}
```

You only escalate when the previous level genuinely doesn't fit.

## Exceptions

- **Apps with offline-first sync** (notes apps, field-data collection): often need a real cache layer (Replicache, RxDB, custom IndexedDB). The simple provider pattern doesn't cover conflict resolution. Document.
- **Apps with heavy realtime collaboration** (multiplayer cursors, CRDTs): need specialized state. Same — document the deviation.

## Quick check

1. Is every piece of state at the lowest level that works?
2. Does each provider expose **actions** (verbs), not raw setters?
3. Is `localStorage` empty of domain state?
4. Are you using zero global state libraries (or one with a justifying ADR)?
5. Do consumers render `loading`, `error`, and `data` explicitly?

Five yeses → you're compliant.
