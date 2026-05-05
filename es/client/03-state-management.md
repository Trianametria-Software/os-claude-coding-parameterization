# 03. Manejo de Estado

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Cuándo usar estado local, cuándo subir a un context, dónde va el data fetching, y qué librerías de estado **no** instalar. El manejo de estado es el área más sobre-ingenierizada de los codebases frontend. La posición default es: **menos es más**.

## El estándar

### La jerarquía

`[RIGID]` Elige el **nivel más bajo** de estado que resuelva el problema:

1. **Estado local del componente** (`useState`) — para estado UI-only de un solo componente: un toggle, un hover, un input de búsqueda.
2. **Subido al padre común más cercano** — cuando dos hermanos necesitan compartir estado.
3. **Provider de feature** (`createContext`) — cuando el estado se comparte entre el layout, forms y contexts de una feature.
4. **Provider app-wide** (en `core/`) — auth, theme, toaster. Cosas que cada feature necesita.
5. **Librería externa de estado** (Redux, Zustand, …) — casi nunca. Documenta por qué si llegas a este nivel.

`[RIGID]` Saltar un nivel necesita razón. Si pones auth en una store de Zustand al día uno, ya sobre-ingenierizaste.

### Estado local

`[RIGID]` `useState` es el default. `useReducer` solo cuando hay 4+ estados con transiciones no triviales y el reducer hace las transiciones más claras que `useState`.

```jsx
// Bien — estado simple, useState basta
const [open, setOpen] = useState(false);

// Mal — useReducer para un booleano
const [state, dispatch] = useReducer(toggleReducer, { open: false });
```

`[GUIDELINE]` Estado local que espeja un valor derivado es un smell. Cómputalo en render o memoiza:

```jsx
// Mal
const [filteredItems, setFilteredItems] = useState([]);
useEffect(() => { setFilteredItems(items.filter(i => i.active)); }, [items]);

// Bien
const filteredItems = useMemo(() => items.filter(i => i.active), [items]);
```

### Providers de feature — el patrón canónico

`[RIGID]` Un provider por **concepto de dominio** dentro de una feature. Una feature puede tener múltiples providers (ej. `KpiProvider`, `OPUSessionProvider`).

`[RIGID]` Template de provider:

```jsx
// features/<f>/contexts/<nombre>.jsx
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
        const toastId = toast.loading('Guardando...');
        try {
            const res = await fetch('POST', null, 'foo', payload);
            if (res?.status === 'success') {
                toast.success('Guardado', { id: toastId });
                await load();
                return res.data;
            }
            toast.error(res?.error || 'Falló', { id: toastId });
        } catch (err) {
            toast.error('Error de red', { id: toastId });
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

### Qué exponen los providers

`[RIGID]` Los providers exponen **acciones nombradas**, no setters crudos cuando hay lógica involucrada.

```jsx
// Mal — el consumidor tiene que saber la forma correcta de llamar setData
return <Ctx.Provider value={{ data, setData }}>{children}</Ctx.Provider>;

// Bien — el consumidor llama un verbo
return <Ctx.Provider value={{ data, save, refetch }}>{children}</Ctx.Provider>;
```

`[RIGID]` Las acciones del provider que hacen mutaciones manejan su propio feedback de toast (`loading → success/error` con `toastId` compartido). El componente que llama `save()` no debería tener que manejar ese ciclo de vida.

`[GUIDELINE]` Forma común del objeto value:
```js
{
    data,                  // estado actual
    loading,               // booleano
    error,                 // último error (opcional)
    refetch,               // re-disparar load
    <verbo>,               // mutaciones: save, create, update, delete
}
```

### Dónde monta el provider

`[RIGID]` El provider envuelve el componente layout, **no** la página:

```jsx
// features/dashboard/layouts/dashboard.jsx
export default function Dashboard() {
    return (
        <KpiProvider>
            <DashboardWrapper />
        </KpiProvider>
    );
}

// pages/admin/dashboard.jsx — la página se mantiene delgada
export default function DashboardPage() {
    return <><Header /><Dashboard /></>;
}
```

Esto mantiene los archivos de página libres de conocimiento específico de feature.

### Múltiples providers en una feature

`[RIGID]` Compón providers en el layout, no en la página:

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

`[GUIDELINE]` El orden importa: providers exteriores no dependen de los interiores. Si `KpiProvider` necesita los datos de `OPUSessionProvider`, monta `OPUSession` primero (exterior).

### Estado cross-feature

`[RIGID]` Si dos features no relacionadas necesitan el mismo estado, el estado vive en `core/`, no en ninguna de las dos.

Ejemplos de providers `core/` legítimos:
- `AuthProvider` (usuario actual, permisos).
- `ToasterProvider` (o solo monta `<Toaster />` de `react-hot-toast` una vez).
- `ThemeProvider` (light/dark).
- `FeatureFlagProvider`.

Ejemplos que **no** deberían estar en `core/`:
- `CowProvider` — específico de dominio, vive en `features/cows/`.
- `DashboardKpiProvider` — específico de feature.

### Ciclo de vida de datos asíncronos

`[RIGID]` Cada load asíncrono sigue este ciclo de vida:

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
        else setError(res?.error || 'Error desconocido');
    } catch (err) {
        setError(err.message);
    } finally {
        setLoading(false);
    }
}, [fetch]);
```

`[GUIDELINE]` Los consumidores renderizan los tres estados explícitamente:

```jsx
function FooView() {
    const { data, loading, error } = useFoo();
    if (loading) return <Spinner />;
    if (error) return <ErrorBanner message={error} />;
    if (!data) return null;
    return <RealView data={data} />;
}
```

### Cosas que NO hacer

`[RIGID]` No instales Redux, MobX, Zustand, Jotai, Recoil, o cualquier librería de estado "por si acaso". La barra es: un problema real, demostrable, que el patrón de provider por feature no puede resolver.

`[RIGID]` No pongas estado de dominio en `localStorage` / `sessionStorage` por "performance". La invalidación de cache es un problema duro que no necesitas.

`[GUIDELINE]` No introduzcas React Query / SWR / TanStack Query a menos que tu proyecto tenga al menos 10 features fetcheando datos. Bajo esa escala el provider por feature es más simple. Por encima, cambia como un refactor deliberado.

`[GUIDELINE]` No hagas que el value del provider sea un objeto inestable cada render:

```jsx
// Mal — value es nuevo objeto cada render → todos los consumidores re-renderean
return <Ctx.Provider value={{ data, load }}>{children}</Ctx.Provider>;
// (Aceptable para árboles de consumidores pequeños; banderea para grandes.)

// Mejor cuando el árbol es grande
const value = useMemo(() => ({ data, load }), [data, load]);
return <Ctx.Provider value={value}>{children}</Ctx.Provider>;
```

## Ejemplos

### Mal: librería de estado para un solo booleano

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

La librería entera es overkill para un toggle UI. `useState` es una línea.

### Bien: escalación progresiva

```jsx
// Paso 1: useState en el componente dueño del toggle
const [open, setOpen] = useState(false);

// Paso 2: subir al padre cuando dos hermanos lo necesitan
function Layout() {
    const [open, setOpen] = useState(false);
    return <><Sidebar open={open} /><Toggle onClick={() => setOpen(!open)} /></>;
}

// Paso 3: context de feature cuando el layout crece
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

Solo escalas cuando el nivel anterior genuinamente no encaja.

## Excepciones

- **Apps con sync offline-first** (apps de notas, recolección de datos en campo): a menudo necesitan una capa de cache real (Replicache, RxDB, IndexedDB custom). El patrón de provider simple no cubre resolución de conflictos. Documenta.
- **Apps con colaboración en tiempo real pesada** (cursores multiplayer, CRDTs): necesitan estado especializado. Igual — documenta la desviación.

## Chequeo rápido

1. ¿Cada pieza de estado está en el nivel más bajo que funciona?
2. ¿Cada provider expone **acciones** (verbos), no setters crudos?
3. ¿`localStorage` está vacío de estado de dominio?
4. ¿Estás usando cero librerías de estado global (o una con un ADR justificándola)?
5. ¿Los consumidores renderean `loading`, `error`, y `data` explícitamente?

Cinco síes → cumples.
