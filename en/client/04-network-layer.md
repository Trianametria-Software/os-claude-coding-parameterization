# 04. Network Layer

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

How the frontend talks to the backend, and the rules that prevent the slow drift into "every feature does HTTP differently". Centralization here pays dividends every time auth changes, every time a header needs to be added, every time you switch backends.

## The standard

### Single client

`[RIGID]` There is exactly **one** HTTP client in the project. Every feature uses it. Direct imports of `axios`, `fetch`, `ky`, etc. inside features are forbidden.

The client lives in `core/network/`:

```
src/core/network/
├── api.js       The configured axios/fetch instance.
├── bridge.js    The thin wrapper that normalizes responses.
├── error.js     Centralized error handling / mapping.
└── hook.jsx    The useBridge hook — what features actually use.
```

`[RIGID]` Features call the backend through `useBridge()`. Period.

```jsx
const { fetch } = useBridge();
const res = await fetch('GET', null, 'kpi/global?from=2026-01-01');
if (res?.status === 'success') setData(res.data);
```

### Response contract

`[RIGID]` Every `fetch` call returns one of two shapes:

```ts
// Success
{ status: 'success', data, code, details? }

// Failure
{ status: 'failed', code, error, details? }
```

The bridge translates HTTP/network errors into the same shape. Features never see raw axios errors.

`[RIGID]` Always check `res?.status === 'success'` before consuming `res.data`. Never trust the data exists.

```jsx
const res = await fetch('GET', null, 'cows');
if (res?.status === 'success') {
    setCows(Array.isArray(res.data) ? res.data : []);
} else {
    toast.error(res?.error || 'Failed to load cows');
}
```

### Endpoint URLs

`[RIGID]` Endpoints are written **without leading slash**:

```js
fetch('GET', null, 'cows/42');           // good
fetch('GET', null, '/cows/42');          // bad
```

The base URL is configured once (in `api.js`); features just append paths.

`[RIGID]` URL segments are `kebab-case`. Query params are `camelCase`:

```js
fetch('GET', null, 'health/body-conditions?farmId=12&status=active');
```

This mirrors the backend contract (see `core/04-api-contract.md`).

### HTTP methods

`[RIGID]` Use the standard verbs:

| Verb | When |
|------|------|
| `GET` | Read. No body. |
| `POST` | Create or non-idempotent action. |
| `PUT` | Update (idempotent). |
| `PATCH` | Partial update. |
| `DELETE` | Delete. |

`[GUIDELINE]` Prefer `PUT` for full-record updates and `PATCH` for partial. Most projects can stick to `PUT` everywhere; the distinction matters mostly for public APIs.

### Loading and error states

`[RIGID]` Every async call follows the lifecycle: **loading → success | error**, surfaced in the UI:

```jsx
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

const load = useCallback(async () => {
    setLoading(true); setError(null);
    try {
        const res = await fetch('GET', null, 'cows');
        if (res?.status === 'success') setCows(res.data);
        else setError(res?.error || 'Failed');
    } finally { setLoading(false); }
}, [fetch]);
```

`[RIGID]` Mutations show toast feedback (loading → success/error) reusing a `toastId`:

```jsx
const save = async (payload) => {
    const toastId = toast.loading('Saving...');
    const res = await fetch('POST', null, 'cows', payload);
    if (res?.status === 'success') {
        toast.success('Saved', { id: toastId });
    } else {
        toast.error(res?.error || 'Failed', { id: toastId });
    }
};
```

### Authentication

`[RIGID]` Auth is handled by the bridge, not by features. The bridge attaches the credential (cookie auto-sent, or Authorization header read from a single source).

`[RIGID]` On `401`, the bridge logs the user out and redirects to `/login`. Features don't replicate this logic.

`[GUIDELINE]` On `403`, the bridge returns the failure to the feature. The feature decides whether to show "no permission" or "ask admin for access". The bridge doesn't redirect for authz failures.

### Timeouts and retries

`[RIGID]` Default timeout: 30 seconds. Long-running endpoints (reports, exports) configure longer per call:

```js
fetch('POST', null, 'reports/export', payload, { timeout: 120000 });
```

`[GUIDELINE]` Idempotent reads (`GET`) may be retried on network errors. Writes are **never** auto-retried by the bridge — duplicate writes are dangerous. If you need retry-on-write, use an `Idempotency-Key` header (see backend contract).

### Binary responses

`[RIGID]` For blobs (PDF download, image preview), pass `responseType: 'blob'` in the extras:

```js
const blob = await fetch('GET', null, 'reports/123.pdf', null, { responseType: 'blob' });
const url = URL.createObjectURL(blob);
window.open(url);
```

The bridge returns the blob directly (not the `{ status, data }` envelope) when this option is set.

### Cancellation

`[GUIDELINE]` In components that re-fetch on prop change (search inputs, filters), use the bridge's cancel-token / AbortController support to cancel stale requests:

```jsx
useEffect(() => {
    const ctrl = new AbortController();
    fetch('GET', null, `search?q=${q}`, null, { signal: ctrl.signal })
        .then(setResults).catch(() => {});
    return () => ctrl.abort();
}, [q]);
```

### Server (alternate base URL)

`[CONTEXTUAL]` The second argument of `fetch` (`server` in our default API) is `null` for the main backend. Pass an alternate base only when explicitly needed (e.g., a separate analytics API):

```js
fetch('GET', 'https://analytics.example.com', 'metrics/daily');
```

`[GUIDELINE]` Multiple alternate servers: define them as constants in `core/network/servers.js`, don't pass raw URLs in features.

### Logging and debugging

`[GUIDELINE]` In dev, the bridge logs each request (method, URL, status, duration) to the console. In production, only failures are logged.

`[RIGID]` Every response carries a `requestId` (echoed from `X-Request-Id` header). The toast on a 5xx error includes it, so users can quote it when reporting bugs:

```jsx
toast.error(`${res?.error || 'Server error'} (id: ${res?.code})`);
```

### What NOT to do

`[RIGID]` Don't import `axios` in a feature. Use `useBridge`.

`[RIGID]` Don't wrap `useBridge` in another hook to "make it more convenient". If you find yourself wanting to, the right answer is usually a feature-level provider that calls `useBridge` once and exposes domain actions.

`[RIGID]` Don't put domain logic in `core/network/`. The bridge knows about `status`, `data`, `error` — not about cows or transfers. Domain interpretation lives in the feature provider.

`[GUIDELINE]` Don't introduce React Query / SWR / TanStack Query in projects under ~10 data-fetching features. The per-feature provider pattern is simpler and good enough at small/medium scale.

## Examples

### Bad: feature imports axios

```jsx
// features/cows/contexts/cow.jsx — DON'T
import axios from 'axios';

const res = await axios.get('/api/cows', { headers: { Authorization: `Bearer ${token}` } });
setCows(res.data);
```

The feature now knows about: the base URL, the auth header, the response shape. Three things that should change in one place are now hard-wired in N features.

### Good: bridge centralizes everything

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

Auth, base URL, error normalization — all hidden behind the bridge. Feature is clean.

## Exceptions

- **Static SPAs that don't talk to a backend** (a docs site with localStorage): no network layer needed; this whole doc is moot.
- **WebSocket / SSE realtime channels**: separate from `useBridge`. Document the connection lifecycle in a `RealtimeProvider` in `core/network/`.

## Quick check

1. Is `axios` imported anywhere outside `core/network/`?
2. Does every endpoint string omit the leading slash?
3. Does every async caller check `res?.status === 'success'`?
4. Do mutations show toast feedback (loading → success/error)?
5. Are 401s handled by the bridge, not by features?

Five answers: no / yes / yes / yes / yes → you're compliant.
