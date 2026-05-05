# 01. Project Structure

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

Where each kind of code lives, what each layer is responsible for, how features are isolated from each other. A frontend that respects this structure stays maintainable as it grows from one page to fifty.

The single biggest cause of frontend rot is **leaky features**: feature A imports a component from feature B, feature B imports a hook from feature C, and within a year your "modular" app is a tangled graph. The rules below are designed to prevent exactly that.

## The standard

### Folder topology

`[RIGID]` Every project has these top-level folders under `src/`:

```
src/
├── app/          Bootstrap. Router config, top-level providers.
│   └── app.jsx   The root component. Tiny.
├── core/         Stateless infrastructure. NO domain knowledge.
│   └── network/  Single HTTP client + the hook that wraps it.
├── common/       Reusable UI atoms, icons, formatters used across features.
├── pages/        Thin pages. Each one composes a Header + a feature layout.
├── features/     Where the product lives.
│   └── <feature>/
│       ├── contexts/   Providers + hooks for state.
│       ├── layouts/    Page-level visual composition.
│       ├── forms/      Forms and interactive sub-blocks.
│       ├── utils/      Pure helpers (no React).
│       └── styles/     Feature-scoped CSS.
└── main.jsx      Entry point. Mounts <App /> to #root.
```

`[RIGID]` Domain code lives only in `features/`. Not in `core/`, not in `common/`, not in `pages/`.

`[RIGID]` `core/` is **infrastructure**, not domain. If a file in `core/` knows what a "cow" or a "transfer" is, it doesn't belong there.

`[RIGID]` `pages/` are dumb. A page renders `<Header />` + the feature's layout component, nothing else. No fetching, no state, no business logic.

```jsx
// pages/admin/dashboard.jsx — GOOD
import Header from '../../features/headers/Header';
import Dashboard from '../../features/dashboard/layouts/dashboard';

export default function DashboardPage() {
    return (
        <>
            <Header />
            <Dashboard />
        </>
    );
}
```

```jsx
// pages/admin/dashboard.jsx — BAD: page is doing the feature's job
export default function DashboardPage() {
    const [kpis, setKpis] = useState();
    useEffect(() => { fetchKpis().then(setKpis); }, []);
    return <div>...</div>;
}
```

### Feature isolation

`[RIGID]` A feature does **not** import from another feature. Period.

If feature A needs data that feature B owns, choose one of:
1. Lift the data to a shared context in `core/` (rare; only if multiple features need it).
2. Lift the shared logic to `common/` (if it's UI/util) or `core/` (if it's infra).
3. Reconsider whether the boundary is in the right place.

`[GUIDELINE]` Feature folders are named after **domain concepts**, not technical concerns: `transfers/`, `cows/`, `dashboard/` — not `tables/`, `forms/`, `helpers/`.

### Layer responsibilities (within a feature)

`[RIGID]`

| Layer | Responsible for | Forbidden from |
|-------|-----------------|----------------|
| `<feature>/contexts/` | State, data fetching, mutations. Exposes a hook. | Rendering UI. |
| `<feature>/layouts/` | Composition: assembles bigger blocks into a page. | Owning shared state (lives in context). Direct fetch (lives in context). |
| `<feature>/forms/` | Interactive sub-blocks (forms, edit modals). | Owning the parent layout. |
| `<feature>/utils/` | Pure helpers: formatters, builders, validators. No React. | Importing React. Side effects. Network calls. |
| `<feature>/styles/` | CSS files scoped to the feature with a feature prefix. | Global selectors that affect other features. |

### Composition pattern

`[RIGID]` A feature exposes its layout component. The layout wraps itself in the providers it needs.

```jsx
// features/dashboard/layouts/dashboard.jsx
function DashboardWrapper() {
    const { kpis, loading } = useKpi();
    return (
        <main className="db-main">
            <TotalsRow data={kpis?.totals} />
            <FunnelSection data={kpis?.funnel} />
            <PendingCard data={kpis?.pending} />
        </main>
    );
}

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

`[GUIDELINE]` Sub-components used **only** by one layout live in the same file as the layout. We don't open a new file for a component nobody else consumes. The bar to extract is the **third** use, not the first.

### Import direction (the dependency rule)

`[RIGID]`

```
pages/                  → features/*, common/*, app/*
features/<x>/layouts/   → features/<x>/contexts/, features/<x>/forms/, features/<x>/utils/, common/*, core/*
features/<x>/contexts/  → features/<x>/utils/, common/*, core/*
features/<x>/forms/     → features/<x>/contexts/, features/<x>/utils/, common/*, core/*
features/<x>/utils/     → (nothing project-specific. Pure JS only.)
features/<x>/styles/    → (nothing — CSS only)
common/                 → core/*
core/                   → core/* (siblings only)
app/                    → core/*, common/*, pages/*
```

`[RIGID]` Forbidden: `features/A → features/B`. Period.

### File placement quick guide

| You want to... | Put it in... |
|----------------|--------------|
| Add a new page route | `pages/<area>/<name>.jsx` (thin) + a layout in the relevant feature |
| Add a new domain concept (e.g., "billing") | New `features/billing/` folder with the four subfolders |
| Add a date formatter used in one feature | `features/<that-feature>/utils/format.js` |
| Add a date formatter used in 3+ features | `common/format/date.js` |
| Add a generic Button component | `common/ui/Button.jsx` (only at the third use) |
| Add a wrapper around the HTTP client | Don't. Use the existing `useBridge` from `core/network/` |
| Add global app-wide state | `core/<concern>/` provider, mounted in `app/app.jsx` |

### Bootstrap

`[RIGID]` `app/app.jsx` mounts:
1. The router.
2. Global providers (auth, theme, top-level toaster).
3. The route-to-page mapping.

Nothing else. No business logic, no feature-specific state.

```jsx
// app/app.jsx
export default function App() {
    return (
        <Router>
            <AuthProvider>
                <Toaster position="top-right" />
                <Routes>
                    <Route path="/" element={<Login />} />
                    <Route path="/admin/dashboard" element={<DashboardPage />} />
                    <Route path="/admin/transfers" element={<TransfersPage />} />
                </Routes>
            </AuthProvider>
        </Router>
    );
}
```

## Examples

### Bad: page does fetching, layout knows about HTTP

```jsx
// pages/admin/transfers.jsx — DON'T
export default function TransfersPage() {
    const [data, setData] = useState();
    useEffect(() => {
        axios.get('/api/transfers').then(r => setData(r.data));
    }, []);
    return <Header />, <TransferList data={data} />;
}
```

The page is doing three jobs. The layout is bypassing the network layer. There's no isolation.

### Good: thin page, feature owns its world

```jsx
// pages/admin/transfers.jsx
export default function TransfersPage() {
    return (
        <>
            <Header />
            <Transfers />
        </>
    );
}

// features/transfers/layouts/transfers.jsx
function TransfersWrapper() {
    const { items, loading } = useTransfers();
    return <TransferList items={items} loading={loading} />;
}

export default function Transfers() {
    return (
        <TransferProvider>
            <TransfersWrapper />
        </TransferProvider>
    );
}

// features/transfers/contexts/transfer.jsx
export function TransferProvider({ children }) {
    const { fetch } = useBridge();
    const [items, setItems] = useState([]);
    const load = useCallback(async () => {
        const res = await fetch('GET', null, 'transfers');
        if (res?.status === 'success') setItems(res.data);
    }, []);
    useEffect(() => { load(); }, [load]);
    return <Ctx.Provider value={{ items, load }}>{children}</Ctx.Provider>;
}
```

Each layer does one thing. The page is one line. The feature is self-contained.

## Exceptions

- **SSR frameworks** (Next.js, Remix): the framework dictates routing and partial structure. Apply the topology *inside* the framework's conventions: e.g., put your `features/` and `core/` under `src/` and let the framework's `app/` or `pages/` directory be your "pages" layer.
- **Library packages** (something publishable to npm): the topology collapses; one folder per public export is fine.

## Quick check

1. Could a new dev guess where to add a new feature without asking?
2. Does any file in `pages/` contain `useState`, `useEffect`, or `fetch`?
3. Does any feature import from another feature?
4. Is the dependency direction one-way?

Four answers: yes / no / no / yes → you're compliant.
