# 04. Capa de Red

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Cómo el frontend le habla al backend, y las reglas que previenen el lento drift hacia "cada feature hace HTTP diferente". La centralización aquí paga dividendos cada vez que cambia auth, cada vez que un header necesita agregarse, cada vez que cambias de backend.

## El estándar

### Cliente único

`[RIGID]` Hay exactamente **un** cliente HTTP en el proyecto. Cada feature lo usa. Imports directos de `axios`, `fetch`, `ky`, etc. dentro de features están prohibidos.

El cliente vive en `core/network/`:

```
src/core/network/
├── api.js       La instancia configurada de axios/fetch.
├── bridge.js    El wrapper delgado que normaliza respuestas.
├── error.js     Manejo / mapeo centralizado de errores.
└── hook.jsx    El hook useBridge — lo que features realmente usan.
```

`[RIGID]` Las features llaman al backend a través de `useBridge()`. Punto.

```jsx
const { fetch } = useBridge();
const res = await fetch('GET', null, 'kpi/global?from=2026-01-01');
if (res?.status === 'success') setData(res.data);
```

### Contrato de respuesta

`[RIGID]` Cada llamada `fetch` devuelve una de dos formas:

```ts
// Éxito
{ status: 'success', data, code, details? }

// Falla
{ status: 'failed', code, error, details? }
```

El bridge traduce errores HTTP/red a la misma forma. Las features nunca ven errores axios crudos.

`[RIGID]` Siempre chequea `res?.status === 'success'` antes de consumir `res.data`. Nunca confíes en que la data existe.

```jsx
const res = await fetch('GET', null, 'cows');
if (res?.status === 'success') {
    setCows(Array.isArray(res.data) ? res.data : []);
} else {
    toast.error(res?.error || 'Falló cargar vacas');
}
```

### URLs de endpoints

`[RIGID]` Los endpoints se escriben **sin slash inicial**:

```js
fetch('GET', null, 'cows/42');           // bien
fetch('GET', null, '/cows/42');          // mal
```

La URL base se configura una vez (en `api.js`); las features solo agregan paths.

`[RIGID]` Los segmentos de URL son `kebab-case`. Los query params son `camelCase`:

```js
fetch('GET', null, 'health/body-conditions?farmId=12&status=active');
```

Esto espeja el contrato del backend (ver `core/04-api-contract.md`).

### Métodos HTTP

`[RIGID]` Usa los verbos estándar:

| Verbo | Cuándo |
|-------|--------|
| `GET` | Lectura. Sin body. |
| `POST` | Creación o acción no-idempotente. |
| `PUT` | Update (idempotente). |
| `PATCH` | Update parcial. |
| `DELETE` | Eliminar. |

`[GUIDELINE]` Prefiere `PUT` para updates de registro completo y `PATCH` para parciales. La mayoría de proyectos pueden usar `PUT` en todos lados; la distinción importa principalmente para APIs públicas.

### Estados de loading y error

`[RIGID]` Cada llamada async sigue el ciclo de vida: **loading → success | error**, surfaceado en la UI:

```jsx
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

const load = useCallback(async () => {
    setLoading(true); setError(null);
    try {
        const res = await fetch('GET', null, 'cows');
        if (res?.status === 'success') setCows(res.data);
        else setError(res?.error || 'Falló');
    } finally { setLoading(false); }
}, [fetch]);
```

`[RIGID]` Las mutaciones muestran feedback de toast (loading → success/error) reutilizando un `toastId`:

```jsx
const save = async (payload) => {
    const toastId = toast.loading('Guardando...');
    const res = await fetch('POST', null, 'cows', payload);
    if (res?.status === 'success') {
        toast.success('Guardado', { id: toastId });
    } else {
        toast.error(res?.error || 'Falló', { id: toastId });
    }
};
```

### Autenticación

`[RIGID]` La auth la maneja el bridge, no las features. El bridge adjunta la credencial (cookie auto-mandada, o header Authorization leído de una sola fuente).

`[RIGID]` Ante `401`, el bridge desloguea al usuario y redirige a `/login`. Las features no replican esta lógica.

`[GUIDELINE]` Ante `403`, el bridge devuelve la falla a la feature. La feature decide si mostrar "sin permiso" o "pídele acceso al admin". El bridge no redirige por fallas de authz.

### Timeouts y retries

`[RIGID]` Timeout default: 30 segundos. Endpoints de larga duración (reportes, exports) configuran más por llamada:

```js
fetch('POST', null, 'reports/export', payload, { timeout: 120000 });
```

`[GUIDELINE]` Lecturas idempotentes (`GET`) pueden reintentarse ante errores de red. Las escrituras **nunca** son auto-reintentadas por el bridge — las escrituras duplicadas son peligrosas. Si necesitas retry-en-escritura, usa un header `Idempotency-Key` (ver contrato de backend).

### Respuestas binarias

`[RIGID]` Para blobs (descarga de PDF, preview de imagen), pasa `responseType: 'blob'` en los extras:

```js
const blob = await fetch('GET', null, 'reports/123.pdf', null, { responseType: 'blob' });
const url = URL.createObjectURL(blob);
window.open(url);
```

El bridge devuelve el blob directo (no el envelope `{ status, data }`) cuando se setea esta opción.

### Cancelación

`[GUIDELINE]` En componentes que re-fetchean ante cambio de prop (search inputs, filtros), usa el cancel-token / AbortController del bridge para cancelar requests stale:

```jsx
useEffect(() => {
    const ctrl = new AbortController();
    fetch('GET', null, `search?q=${q}`, null, { signal: ctrl.signal })
        .then(setResults).catch(() => {});
    return () => ctrl.abort();
}, [q]);
```

### Server (URL base alternativa)

`[CONTEXTUAL]` El segundo argumento de `fetch` (`server` en nuestra API default) es `null` para el backend principal. Pasa una base alternativa solo cuando se necesita explícitamente (ej. una API de analytics separada):

```js
fetch('GET', 'https://analytics.example.com', 'metrics/daily');
```

`[GUIDELINE]` Múltiples servers alternativos: defínelos como constantes en `core/network/servers.js`, no pases URLs crudas en features.

### Logging y debugging

`[GUIDELINE]` En dev, el bridge loguea cada request (método, URL, status, duración) a la consola. En producción, solo las fallas se loguean.

`[RIGID]` Cada respuesta lleva un `requestId` (eco del header `X-Request-Id`). El toast en un error 5xx lo incluye, para que los usuarios puedan citarlo al reportar bugs:

```jsx
toast.error(`${res?.error || 'Error de servidor'} (id: ${res?.code})`);
```

### Qué NO hacer

`[RIGID]` No importes `axios` en una feature. Usa `useBridge`.

`[RIGID]` No envuelvas `useBridge` en otro hook para "hacerlo más conveniente". Si te encuentras queriendo, la respuesta correcta usualmente es un provider a nivel feature que llama `useBridge` una vez y expone acciones de dominio.

`[RIGID]` No pongas lógica de dominio en `core/network/`. El bridge sabe de `status`, `data`, `error` — no de vacas o transferencias. La interpretación de dominio vive en el provider de feature.

`[GUIDELINE]` No introduzcas React Query / SWR / TanStack Query en proyectos bajo ~10 features fetcheando datos. El patrón de provider por feature es más simple y suficientemente bueno a pequeña/mediana escala.

## Ejemplos

### Mal: feature importa axios

```jsx
// features/cows/contexts/cow.jsx — NO HACER
import axios from 'axios';

const res = await axios.get('/api/cows', { headers: { Authorization: `Bearer ${token}` } });
setCows(res.data);
```

La feature ahora sabe de: la URL base, el header de auth, la forma de respuesta. Tres cosas que deberían cambiar en un solo lugar ahora están hard-wired en N features.

### Bien: el bridge centraliza todo

```jsx
// features/cows/contexts/cow.jsx
import { useBridge } from '../../../core/network/hook';

export function CowProvider({ children }) {
    const { fetch } = useBridge();
    const [cows, setCows] = useState([]);

    const load = useCallback(async () => {
        const res = await fetch('GET', null, 'cows');
        if (res?.status === 'success') setCows(res.data);
    }, [fetch]);

    useEffect(() => { load(); }, [load]);

    return <Ctx.Provider value={{ cows, refetch: load }}>{children}</Ctx.Provider>;
}
```

Auth, URL base, normalización de errores — todo escondido detrás del bridge. La feature está limpia.

## Excepciones

- **SPAs estáticos que no le hablan a un backend** (un sitio de docs con localStorage): no se necesita capa de red; este doc entero es moot.
- **Canales realtime WebSocket / SSE**: separados de `useBridge`. Documenta el ciclo de vida de la conexión en un `RealtimeProvider` en `core/network/`.

## Chequeo rápido

1. ¿`axios` está importado en algún lugar fuera de `core/network/`?
2. ¿Cada string de endpoint omite el slash inicial?
3. ¿Cada caller async chequea `res?.status === 'success'`?
4. ¿Las mutaciones muestran feedback de toast (loading → success/error)?
5. ¿Los 401 los maneja el bridge, no las features?

Cinco respuestas: no / sí / sí / sí / sí → cumples.
