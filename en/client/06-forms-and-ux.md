# 06. Forms & UX

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

The micro-decisions that decide whether your app feels solid or janky: how forms validate, how errors look, when to confirm a destructive action, what loading looks like.

These rules are deliberately conservative. Boring forms are good forms.

## The standard

### Forms

`[RIGID]` Forms are **controlled components**. Every input has a `value` and `onChange` bound to React state.

```jsx
const [name, setName] = useState('');
<input value={name} onChange={(e) => setName(e.target.value)} />
```

`[GUIDELINE]` For very small forms (1-3 fields), local `useState` per field is fine. For bigger forms, group into one state object:

```jsx
const [form, setForm] = useState({ name: '', email: '', age: '' });
const update = (k) => (e) => setForm(f => ({ ...f, [k]: e.target.value }));

<input value={form.name} onChange={update('name')} />
<input value={form.email} onChange={update('email')} />
```

`[CONTEXTUAL]` Form libraries (`react-hook-form`, `formik`) are permitted on forms with 6+ fields and complex validation. For smaller forms they add more friction than they remove.

### Validation

`[RIGID]` Validate on **submit**, not on every keystroke. Inline-as-you-type validation interrupts the user's thinking.

`[CONTEXTUAL]` Exception: format-checking inputs (email, phone, postal code) may show inline feedback on blur. Required-field markers don't appear until the user tries to submit.

`[RIGID]` On validation failure: show errors near the offending fields **and** scroll the first error into view. Do not just disable the submit button — users can't tell why.

```jsx
function CowForm() {
    const [form, setForm] = useState({ name: '' });
    const [errors, setErrors] = useState({});

    const submit = async () => {
        const e = {};
        if (!form.name.trim()) e.name = 'Required';
        setErrors(e);
        if (Object.keys(e).length) return;

        const res = await save(form);
        if (res?.fields) setErrors(res.fields);   // server-side errors
    };

    return (
        <form onSubmit={(e) => { e.preventDefault(); submit(); }}>
            <label>Name</label>
            <input value={form.name} onChange={e => setForm({ ...form, name: e.target.value })} />
            {errors.name && <p className="form-error">{errors.name}</p>}
            <button type="submit">Save</button>
        </form>
    );
}
```

### Date inputs

`[RIGID]` Use `<input type="date">` (or `type="datetime-local"`) by default. Native is good enough; date-picker libraries add 50KB and accessibility headaches.

`[RIGID]` Date format on the wire: ISO 8601 (`YYYY-MM-DD` for date-only, full ISO for datetime). The display format is the formatter's job.

```jsx
<input type="date" value={form.birthdate} onChange={e => setForm({ ...form, birthdate: e.target.value })} />
// e.target.value is already "2026-05-05"
```

### Select / dropdowns

`[GUIDELINE]` Native `<select>` for short lists (<20 options). Custom dropdown only when:
- Options exceed 20 and need search.
- You need multi-select with chips.
- The design needs custom rendering per option (e.g., avatar + name).

When custom: prefer your component-library's component (Material UI's `Autocomplete`, etc.) over a fresh implementation.

### Search inputs (with debounce)

`[RIGID]` Debounce search inputs. Default: **400ms** of inactivity before firing the query.

```jsx
const [q, setQ] = useState('');
const [results, setResults] = useState([]);

useEffect(() => {
    if (!q) { setResults([]); return; }
    const handle = setTimeout(async () => {
        const res = await fetch('GET', null, `search?q=${encodeURIComponent(q)}`);
        if (res?.status === 'success') setResults(res.data);
    }, 400);
    return () => clearTimeout(handle);
}, [q]);
```

### Toasts (the official feedback channel)

`[RIGID]` `react-hot-toast` (or your equivalent) is the canonical channel for action feedback. Not `alert()`, not console logs, not modal popups.

`[RIGID]` Mutation lifecycle: **loading → success | error**, with a shared `toastId`:

```jsx
const toastId = toast.loading('Saving...');
try {
    const res = await fetch('POST', null, 'cows', payload);
    if (res?.status === 'success') toast.success('Saved', { id: toastId });
    else toast.error(res?.error || 'Failed', { id: toastId });
} catch {
    toast.error('Network error', { id: toastId });
}
```

`[GUIDELINE]` Toast position: top-right (web), top-center (mobile-first apps). Mount the `<Toaster />` once in `app.jsx`.

`[GUIDELINE]` Toast duration: success 3s, error 5-8s (errors stay longer because users want to read them).

### Destructive confirmations

`[RIGID]` Destructive actions (delete, deactivate, irreversible writes) require an explicit confirmation. **Never `window.confirm`** — it's ugly, blocking, and inconsistent across browsers.

`[RIGID]` Use a modal owned by the feature, or a confirmation toast with explicit yes/no buttons.

```jsx
function DeleteCowButton({ id }) {
    const [open, setOpen] = useState(false);

    const confirm = async () => {
        setOpen(false);
        const toastId = toast.loading('Deleting...');
        const res = await fetch('DELETE', null, `cows/${id}`);
        if (res?.status === 'success') toast.success('Deleted', { id: toastId });
        else toast.error(res?.error || 'Failed', { id: toastId });
    };

    return (
        <>
            <button onClick={() => setOpen(true)}>Delete</button>
            {open && (
                <ConfirmModal
                    title="Delete this cow?"
                    body="This cannot be undone."
                    onConfirm={confirm}
                    onCancel={() => setOpen(false)}
                />
            )}
        </>
    );
}
```

`[GUIDELINE]` For high-impact destructive actions ("delete entire farm"), require the user to type the entity name to confirm.

### Loading states

`[RIGID]` Every async operation has a visible loading indicator. Choose one based on the duration:

| Expected duration | Indicator |
|-------------------|-----------|
| <400ms | None — too fast to bother. |
| 400ms – 2s | Inline spinner / skeleton in place of content. |
| 2s – 10s | Skeleton + a "loading…" text label. |
| >10s | Full progress bar or step indicator. Tell the user what's happening. |

`[GUIDELINE]` Skeleton screens beat spinners for content-heavy views. They give the user a sense of layout before the data arrives.

### Empty states

`[RIGID]` Every list view handles the empty case with a meaningful message — never a blank area.

```jsx
if (!loading && items.length === 0) {
    return (
        <div className="empty-state">
            <h3>No cows yet</h3>
            <p>Start by adding your first cow.</p>
            <button onClick={() => setOpen(true)}>Add cow</button>
        </div>
    );
}
```

`[GUIDELINE]` The empty state often has a primary action. "No data" is rarely the user's intent; help them out.

### Error states

`[RIGID]` When data fails to load, show an error banner with the option to retry, not just a silent absence:

```jsx
if (error) {
    return (
        <div className="error-banner">
            <p>{error}</p>
            <button onClick={refetch}>Try again</button>
        </div>
    );
}
```

### Disabled vs enabled buttons

`[RIGID]` Disable submit buttons while a mutation is in flight (prevent double-submit). Re-enable on success/error.

```jsx
<button type="submit" disabled={saving}>
    {saving ? 'Saving...' : 'Save'}
</button>
```

`[GUIDELINE]` Don't disable buttons preemptively because of validation. Let the user click and see the error — disabled buttons are mysterious.

### Accessibility (the floor)

`[RIGID]` Every input has an associated `<label>` (via `htmlFor` or wrapping). No placeholder-as-label.

`[RIGID]` Buttons are `<button>` elements (or have `role="button"` and keyboard handlers). Never `<div onClick>` for actions.

`[RIGID]` Form errors are announced to screen readers. Use `aria-invalid` on the input and `aria-describedby` linking to the error text.

`[GUIDELINE]` Tab order should match visual order. Test with the keyboard once before merging.

### Optimistic UI

`[CONTEXTUAL]` Optimistic updates (show the new state before the server confirms) are permitted only for low-risk, easily-reversible actions (toggles, reorderings). For destructive or high-stakes actions, wait for the server.

```jsx
// OK to do optimistically
const togglePin = (id) => {
    setItems(items.map(i => i.id === id ? { ...i, pinned: !i.pinned } : i));
    fetch('POST', null, `items/${id}/toggle-pin`).catch(() => refetch());
};
```

## Examples

### Bad: window.confirm + alert + axios in a component

```jsx
function DeleteButton({ id }) {
    return (
        <button onClick={() => {
            if (window.confirm('Delete?')) {
                axios.delete(`/api/cows/${id}`).then(() => alert('done'));
            }
        }}>Delete</button>
    );
}
```

Three rule violations in five lines.

### Good: feature-owned confirmation, bridge, toast lifecycle

(See "Destructive confirmations" example above.)

## Exceptions

- **Internal admin tools used by ≤5 people**: skip empty-state polish; functional is enough.
- **Game UIs / canvas-based apps**: most rules don't apply; you're rendering with totally different primitives.

## Quick check

1. Does every form validate on submit and show errors near the field?
2. Are toasts the only feedback channel for actions?
3. Are destructive actions confirmed via a modal or button-in-toast (no `window.confirm`)?
4. Do empty / error / loading states each have a deliberate UI?
5. Does every input have a label?
6. Is the submit button disabled while saving?

Six yeses → you're compliant.
