# 06. Formularios y UX

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Las micro-decisiones que deciden si tu app se siente sólida o desprolija: cómo validan los formularios, cómo se ven los errores, cuándo confirmar una acción destructiva, cómo se ve el loading.

Estas reglas son deliberadamente conservadoras. Los formularios aburridos son buenos formularios.

## El estándar

### Formularios

`[RIGID]` Los formularios son **componentes controlados**. Cada input tiene un `value` y `onChange` ligado a estado de React.

```jsx
const [name, setName] = useState('');
<input value={name} onChange={(e) => setName(e.target.value)} />
```

`[GUIDELINE]` Para forms muy chicos (1-3 campos), `useState` local por campo está bien. Para forms más grandes, agrupa en un objeto de estado:

```jsx
const [form, setForm] = useState({ name: '', email: '', age: '' });
const update = (k) => (e) => setForm(f => ({ ...f, [k]: e.target.value }));

<input value={form.name} onChange={update('name')} />
<input value={form.email} onChange={update('email')} />
```

`[CONTEXTUAL]` Las librerías de form (`react-hook-form`, `formik`) se permiten en forms con 6+ campos y validación compleja. Para forms más chicos agregan más fricción de la que quitan.

### Validación

`[RIGID]` Valida en **submit**, no en cada keystroke. La validación inline-mientras-tipeas interrumpe el pensamiento del usuario.

`[CONTEXTUAL]` Excepción: inputs de chequeo de formato (email, teléfono, código postal) pueden mostrar feedback inline en blur. Los marcadores de campo requerido no aparecen hasta que el usuario intenta hacer submit.

`[RIGID]` Ante falla de validación: muestra errores cerca de los campos ofensores **y** scrollea el primer error a la vista. No solo deshabilites el botón submit — los usuarios no pueden saber por qué.

```jsx
function CowForm() {
    const [form, setForm] = useState({ name: '' });
    const [errors, setErrors] = useState({});

    const submit = async () => {
        const e = {};
        if (!form.name.trim()) e.name = 'Requerido';
        setErrors(e);
        if (Object.keys(e).length) return;

        const res = await save(form);
        if (res?.fields) setErrors(res.fields);   // errores server-side
    };

    return (
        <form onSubmit={(e) => { e.preventDefault(); submit(); }}>
            <label>Nombre</label>
            <input value={form.name} onChange={e => setForm({ ...form, name: e.target.value })} />
            {errors.name && <p className="form-error">{errors.name}</p>}
            <button type="submit">Guardar</button>
        </form>
    );
}
```

### Inputs de fecha

`[RIGID]` Usa `<input type="date">` (o `type="datetime-local"`) por default. El nativo es suficientemente bueno; las librerías de date-picker agregan 50KB y dolores de cabeza de accesibilidad.

`[RIGID]` Formato de fecha en el wire: ISO 8601 (`YYYY-MM-DD` para solo fecha, ISO completo para datetime). El formato de display es trabajo del formatter.

```jsx
<input type="date" value={form.birthdate} onChange={e => setForm({ ...form, birthdate: e.target.value })} />
// e.target.value ya es "2026-05-05"
```

### Select / dropdowns

`[GUIDELINE]` `<select>` nativo para listas cortas (<20 opciones). Dropdown custom solo cuando:
- Las opciones exceden 20 y necesitan búsqueda.
- Necesitas multi-select con chips.
- El diseño necesita render custom por opción (ej. avatar + nombre).

Cuando custom: prefiere el componente de tu librería de componentes (Material UI's `Autocomplete`, etc.) sobre una implementación fresca.

### Inputs de búsqueda (con debounce)

`[RIGID]` Debouncea inputs de búsqueda. Default: **400ms** de inactividad antes de disparar el query.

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

### Toasts (el canal oficial de feedback)

`[RIGID]` `react-hot-toast` (o tu equivalente) es el canal canónico para feedback de acción. No `alert()`, no logs de consola, no popups modales.

`[RIGID]` Ciclo de vida de mutación: **loading → success | error**, con un `toastId` compartido:

```jsx
const toastId = toast.loading('Guardando...');
try {
    const res = await fetch('POST', null, 'cows', payload);
    if (res?.status === 'success') toast.success('Guardado', { id: toastId });
    else toast.error(res?.error || 'Falló', { id: toastId });
} catch {
    toast.error('Error de red', { id: toastId });
}
```

`[GUIDELINE]` Posición del toast: top-right (web), top-center (apps mobile-first). Monta el `<Toaster />` una vez en `app.jsx`.

`[GUIDELINE]` Duración de toast: éxito 3s, error 5-8s (los errores se quedan más porque los usuarios quieren leerlos).

### Confirmaciones destructivas

`[RIGID]` Las acciones destructivas (eliminar, desactivar, escrituras irreversibles) requieren una confirmación explícita. **Nunca `window.confirm`** — es feo, bloqueante, e inconsistente entre navegadores.

`[RIGID]` Usa un modal owned por la feature, o un toast de confirmación con botones explícitos sí/no.

```jsx
function DeleteCowButton({ id }) {
    const [open, setOpen] = useState(false);

    const confirm = async () => {
        setOpen(false);
        const toastId = toast.loading('Eliminando...');
        const res = await fetch('DELETE', null, `cows/${id}`);
        if (res?.status === 'success') toast.success('Eliminado', { id: toastId });
        else toast.error(res?.error || 'Falló', { id: toastId });
    };

    return (
        <>
            <button onClick={() => setOpen(true)}>Eliminar</button>
            {open && (
                <ConfirmModal
                    title="¿Eliminar esta vaca?"
                    body="Esto no se puede deshacer."
                    onConfirm={confirm}
                    onCancel={() => setOpen(false)}
                />
            )}
        </>
    );
}
```

`[GUIDELINE]` Para acciones destructivas de alto impacto ("eliminar finca completa"), requiere que el usuario tipee el nombre de la entidad para confirmar.

### Estados de loading

`[RIGID]` Cada operación async tiene un indicador visible de loading. Elige uno basado en la duración:

| Duración esperada | Indicador |
|-------------------|-----------|
| <400ms | Ninguno — muy rápido para molestar. |
| 400ms – 2s | Spinner inline / skeleton en lugar del contenido. |
| 2s – 10s | Skeleton + un label "cargando…". |
| >10s | Barra de progreso completa o indicador de pasos. Dile al usuario qué está pasando. |

`[GUIDELINE]` Las pantallas skeleton le ganan a los spinners para vistas content-heavy. Le dan al usuario una idea del layout antes de que llegue la data.

### Estados vacíos

`[RIGID]` Cada vista de lista maneja el caso vacío con un mensaje significativo — nunca un área en blanco.

```jsx
if (!loading && items.length === 0) {
    return (
        <div className="empty-state">
            <h3>Aún no hay vacas</h3>
            <p>Empieza agregando tu primera vaca.</p>
            <button onClick={() => setOpen(true)}>Agregar vaca</button>
        </div>
    );
}
```

`[GUIDELINE]` El empty state a menudo tiene una acción primaria. "Sin datos" rara vez es la intención del usuario; ayúdalo.

### Estados de error

`[RIGID]` Cuando los datos fallan en cargar, muestra un banner de error con la opción de reintentar, no solo una ausencia silenciosa:

```jsx
if (error) {
    return (
        <div className="error-banner">
            <p>{error}</p>
            <button onClick={refetch}>Reintentar</button>
        </div>
    );
}
```

### Botones disabled vs enabled

`[RIGID]` Deshabilita botones submit mientras una mutación está en vuelo (previene doble-submit). Re-habilita en éxito/error.

```jsx
<button type="submit" disabled={saving}>
    {saving ? 'Guardando...' : 'Guardar'}
</button>
```

`[GUIDELINE]` No deshabilites botones preventivamente por validación. Deja que el usuario clickee y vea el error — los botones disabled son misteriosos.

### Accesibilidad (el piso)

`[RIGID]` Cada input tiene un `<label>` asociado (vía `htmlFor` o envolviendo). No placeholder-as-label.

`[RIGID]` Los botones son elementos `<button>` (o tienen `role="button"` y handlers de teclado). Nunca `<div onClick>` para acciones.

`[RIGID]` Los errores de form se anuncian a screen readers. Usa `aria-invalid` en el input y `aria-describedby` lincando al texto del error.

`[GUIDELINE]` El orden del tab debería matchear el orden visual. Testea con el teclado una vez antes de mergear.

### UI optimista

`[CONTEXTUAL]` Los updates optimistas (mostrar el nuevo estado antes de que el servidor confirme) se permiten solo para acciones de bajo riesgo, fácilmente reversibles (toggles, reorderings). Para acciones destructivas o de alto impacto, espera al servidor.

```jsx
// OK hacer optimistamente
const togglePin = (id) => {
    setItems(items.map(i => i.id === id ? { ...i, pinned: !i.pinned } : i));
    fetch('POST', null, `items/${id}/toggle-pin`).catch(() => refetch());
};
```

## Ejemplos

### Mal: window.confirm + alert + axios en un componente

```jsx
function DeleteButton({ id }) {
    return (
        <button onClick={() => {
            if (window.confirm('¿Eliminar?')) {
                axios.delete(`/api/cows/${id}`).then(() => alert('listo'));
            }
        }}>Eliminar</button>
    );
}
```

Tres violaciones de regla en cinco líneas.

### Bien: confirmación owned por feature, bridge, ciclo de vida de toast

(Ver ejemplo de "Confirmaciones destructivas" arriba.)

## Excepciones

- **Herramientas internas usadas por ≤5 personas**: salta el pulido de empty-state; funcional es suficiente.
- **UIs de juego / apps basadas en canvas**: la mayoría de reglas no aplican; estás renderizando con primitivas totalmente diferentes.

## Chequeo rápido

1. ¿Cada formulario valida en submit y muestra errores cerca del campo?
2. ¿Los toasts son el único canal de feedback para acciones?
3. ¿Las acciones destructivas se confirman vía modal o botón-en-toast (sin `window.confirm`)?
4. ¿Empty / error / loading states cada uno tiene una UI deliberada?
5. ¿Cada input tiene un label?
6. ¿El botón submit está disabled mientras se guarda?

Seis síes → cumples.
