# 01. Estructura del Proyecto

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Dónde vive cada tipo de código, de qué es responsable cada capa, cómo las features se aíslan unas de otras. Un frontend que respeta esta estructura se mantiene mantenible mientras crece de una página a cincuenta.

La causa más grande de la podredumbre del frontend son las **features con fugas**: la feature A importa un componente de la feature B, la feature B importa un hook de la feature C, y en un año tu app "modular" es un grafo enredado. Las reglas abajo están diseñadas para prevenir exactamente eso.

## El estándar

### Topología de carpetas

`[RIGID]` Cada proyecto tiene estas carpetas top-level bajo `src/`:

```
src/
├── app/          Bootstrap. Config del router, providers top-level.
│   └── app.jsx   El componente raíz. Pequeño.
├── core/         Infraestructura sin estado. SIN conocimiento de dominio.
│   └── network/  Único cliente HTTP + el hook que lo envuelve.
├── common/       Átomos UI reusables, iconos, formatters usados entre features.
├── pages/        Páginas delgadas. Cada una compone Header + layout de feature.
├── features/     Donde vive el producto.
│   └── <feature>/
│       ├── contexts/   Providers + hooks para estado.
│       ├── layouts/    Composición visual a nivel página.
│       ├── forms/      Formularios y sub-bloques interactivos.
│       ├── utils/      Helpers puros (sin React).
│       └── styles/     CSS scoped al feature.
└── main.jsx      Entry point. Monta <App /> en #root.
```

`[RIGID]` El código de dominio vive solo en `features/`. No en `core/`, no en `common/`, no en `pages/`.

`[RIGID]` `core/` es **infraestructura**, no dominio. Si un archivo en `core/` sabe qué es una "vaca" o una "transferencia", no pertenece ahí.

`[RIGID]` Las `pages/` son tontas. Una página renderiza `<Header />` + el componente layout del feature, nada más. Sin fetching, sin estado, sin lógica de negocio.

```jsx
// pages/admin/dashboard.jsx — BIEN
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
// pages/admin/dashboard.jsx — MAL: la página está haciendo el trabajo de la feature
export default function DashboardPage() {
    const [kpis, setKpis] = useState();
    useEffect(() => { fetchKpis().then(setKpis); }, []);
    return <div>...</div>;
}
```

### Aislamiento de features

`[RIGID]` Una feature **no** importa de otra feature. Punto.

Si la feature A necesita datos que la feature B es dueña, elige uno de:
1. Sube los datos a un context compartido en `core/` (raro; solo si múltiples features los necesitan).
2. Sube la lógica compartida a `common/` (si es UI/util) o `core/` (si es infra).
3. Reconsidera si el límite está en el lugar correcto.

`[GUIDELINE]` Las carpetas de feature se nombran por **conceptos de dominio**, no por concerns técnicos: `transfers/`, `cows/`, `dashboard/` — no `tables/`, `forms/`, `helpers/`.

### Responsabilidades por capa (dentro de una feature)

`[RIGID]`

| Capa | Responsable de | Le está prohibido |
|------|----------------|-------------------|
| `<feature>/contexts/` | Estado, data fetching, mutaciones. Expone un hook. | Renderizar UI. |
| `<feature>/layouts/` | Composición: ensambla bloques grandes en una página. | Ser dueño de estado compartido (vive en context). Fetch directo (vive en context). |
| `<feature>/forms/` | Sub-bloques interactivos (formularios, modales de edición). | Ser dueño del layout padre. |
| `<feature>/utils/` | Helpers puros: formatters, builders, validadores. Sin React. | Importar React. Side effects. Llamadas de red. |
| `<feature>/styles/` | Archivos CSS scoped al feature con prefijo de feature. | Selectores globales que afecten otras features. |

### Patrón de composición

`[RIGID]` Una feature expone su componente layout. El layout se envuelve a sí mismo en los providers que necesita.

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

`[GUIDELINE]` Sub-componentes usados **solo** por un layout viven en el mismo archivo del layout. No abrimos un archivo nuevo para un componente que nadie más consume. La barra para extraer es el **tercer** uso, no el primero.

### Dirección de imports (la regla de dependencia)

`[RIGID]`

```
pages/                  → features/*, common/*, app/*
features/<x>/layouts/   → features/<x>/contexts/, features/<x>/forms/, features/<x>/utils/, common/*, core/*
features/<x>/contexts/  → features/<x>/utils/, common/*, core/*
features/<x>/forms/     → features/<x>/contexts/, features/<x>/utils/, common/*, core/*
features/<x>/utils/     → (nada específico del proyecto. Solo JS puro.)
features/<x>/styles/    → (nada — solo CSS)
common/                 → core/*
core/                   → core/* (solo hermanos)
app/                    → core/*, common/*, pages/*
```

`[RIGID]` Prohibido: `features/A → features/B`. Punto.

### Guía rápida de ubicación de archivos

| Quieres... | Ponlo en... |
|-------------|-------------|
| Agregar una nueva ruta de página | `pages/<area>/<nombre>.jsx` (delgado) + un layout en la feature relevante |
| Agregar un nuevo concepto de dominio (ej. "billing") | Nueva carpeta `features/billing/` con las cuatro subcarpetas |
| Agregar un date formatter usado en una feature | `features/<esa-feature>/utils/format.js` |
| Agregar un date formatter usado en 3+ features | `common/format/date.js` |
| Agregar un componente Button genérico | `common/ui/Button.jsx` (solo al tercer uso) |
| Agregar un wrapper sobre el cliente HTTP | No. Usa el `useBridge` existente de `core/network/` |
| Agregar estado app-wide global | Provider de `core/<concern>/`, montado en `app/app.jsx` |

### Bootstrap

`[RIGID]` `app/app.jsx` monta:
1. El router.
2. Providers globales (auth, theme, toaster top-level).
3. El mapeo de rutas a páginas.

Nada más. Sin lógica de negocio, sin estado específico de feature.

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

## Ejemplos

### Mal: página haciendo fetching, layout sabiendo de HTTP

```jsx
// pages/admin/transfers.jsx — NO HACER
export default function TransfersPage() {
    const [data, setData] = useState();
    useEffect(() => {
        axios.get('/api/transfers').then(r => setData(r.data));
    }, []);
    return <Header />, <TransferList data={data} />;
}
```

La página está haciendo tres trabajos. El layout está bypaseando la capa de red. No hay aislamiento.

### Bien: página delgada, feature dueña de su mundo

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

Cada capa hace una cosa. La página es una línea. La feature está self-contained.

## Excepciones

- **Frameworks SSR** (Next.js, Remix): el framework dicta el ruteo y parte de la estructura. Aplica la topología *dentro* de las convenciones del framework: ej. pon tus `features/` y `core/` bajo `src/` y deja que el directorio `app/` o `pages/` del framework sea tu capa de "pages".
- **Paquetes de librería** (algo publicable a npm): la topología colapsa; una carpeta por export público está bien.

## Chequeo rápido

1. ¿Un dev nuevo podría adivinar dónde agregar una feature nueva sin preguntar?
2. ¿Algún archivo en `pages/` contiene `useState`, `useEffect`, o `fetch`?
3. ¿Alguna feature importa de otra feature?
4. ¿La dirección de dependencia es de una sola vía?

Cuatro respuestas: sí / no / no / sí → cumples.
