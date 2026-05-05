# 05. Estilos

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable
Aplica a: Todos los proyectos SPA frontend.

## Propósito

Cómo se escribe, scopea y nombra el CSS. La meta: una hoja de estilos que puedas leer en seis meses y saber inmediatamente a qué feature pertenece, qué controla, y cómo extenderla sin romper otras tres.

## El estándar

### Estrategia CSS

`[RIGID]` **Archivos CSS planos** scoped por feature. Sin CSS-in-JS, sin Tailwind, sin styled-components, sin Emotion.

Razones:
- CSS plano funciona en cada herramienta (devtools, IDE, navegador, agentes).
- Curva de aprendizaje más baja para newcomers.
- Bundle más pequeño (sin runtime).
- Las convenciones en este doc hacen la mayor parte de lo que prometen los frameworks de utilidades/CSS-in-JS (scoping, predictibilidad) sin su costo.

`[CONTEXTUAL]` Si tu proyecto ya usa Tailwind o styled-components, **no migres**. Aplica el espíritu de estas reglas dentro de tu herramienta existente. Las reglas abajo están escritas para CSS plano pero los principios (scoping por feature, nombrado BEM, sin selectores globales) traducen.

### Ubicación de archivos

`[RIGID]` El CSS de feature vive en `features/<feature>/styles/<nombre>.css`. El archivo de layout lo importa una vez al tope:

```jsx
// features/dashboard/layouts/dashboard.jsx
import './styles/dashboard.css';
```

`[GUIDELINE]` Un archivo CSS por bloque lógico. `dashboard.css` cubre el layout del dashboard. Features grandes pueden partir: `dashboard-totals.css`, `dashboard-funnel.css`.

### Nombrado (BEM-ish con prefijo de feature)

`[RIGID]` Cada clase empieza con un **prefijo de feature** de 2-3 letras:

| Feature | Prefijo |
|---------|---------|
| `dashboard` | `db-` |
| `transfers` | `tr-` |
| `cows` | `cw-` |
| `auth` | `au-` |
| `common/ui` | `ui-` |

`[RIGID]` Dentro de una feature, usa estructura tipo BEM:

```
<prefijo>-<block>                 ej. db-card
<prefijo>-<block>__<element>      ej. db-card__title
<prefijo>-<block>--<modifier>     ej. db-card--active
```

```css
/* dashboard.css */
.db-card { padding: 16px; border-radius: 8px; background: #fff; }
.db-card__title { font-size: 14px; color: #666; }
.db-card__value { font-size: 24px; font-weight: 600; }
.db-card--active { border: 2px solid var(--accent); }
.db-card--low { background: #fef2f2; }
.db-card--mid { background: #fef3c7; }
.db-card--high { background: #d1fae5; }
```

`[RIGID]` Los selectores globales (`button { ... }`, `.button { ... }` sin prefijo) están prohibidos dentro del CSS de feature. Sangrarán a otras features.

### Variantes por estado

`[RIGID]` Las variantes (niveles de urgencia, estados, tamaños) son **clases modificadoras hermanas** sobre el mismo bloque:

```css
.db-card--low   { background: #fef2f2; }
.db-card--mid   { background: #fef3c7; }
.db-card--high  { background: #d1fae5; }
```

Uso:

```jsx
<div className={`db-card db-card--${level}`}>...</div>
```

### Colores / valores dinámicos

`[RIGID]` Cuando el valor se computa en JS (color de tema, banda de gráfico), pásalo como propiedad CSS custom:

```jsx
<div className="db-card" style={{ '--accent': computedColor }}>...</div>
```

```css
.db-card { background: var(--accent, #fff); border-color: var(--accent, #ddd); }
```

`[RIGID]` `style` inline es **solo** para variables y valores dinámicos. Nunca para estilos estáticos ("solo pon `color: red`"). Estilos estáticos van en el archivo CSS.

### Tokens / variables

`[RIGID]` Los tokens de diseño globales (paleta de colores, escala de espaciado, escala tipográfica) viven en un archivo: `src/global/tokens.css`. Importado una vez en `app.jsx`:

```css
:root {
    --color-primary: #2563eb;
    --color-success: #10b981;
    --color-danger:  #ef4444;
    --color-text:    #1f2937;
    --color-muted:   #6b7280;

    --space-1: 4px;
    --space-2: 8px;
    --space-3: 12px;
    --space-4: 16px;
    --space-6: 24px;
    --space-8: 32px;

    --radius-sm: 4px;
    --radius-md: 8px;
    --radius-lg: 16px;

    --font-size-sm: 12px;
    --font-size-md: 14px;
    --font-size-lg: 18px;
    --font-size-xl: 24px;
}
```

`[RIGID]` El CSS de feature usa estos tokens, no valores crudos:

```css
/* Mal */
.db-card { padding: 16px; color: #1f2937; }

/* Bien */
.db-card { padding: var(--space-4); color: var(--color-text); }
```

### Diseño responsive

`[GUIDELINE]` Mobile-first: escribe los estilos mobile, luego agrega `@media (min-width: ...)` para pantallas más grandes.

`[GUIDELINE]` Breakpoints estándar (define una vez en `tokens.css`):

```css
:root {
    --bp-sm: 640px;
    --bp-md: 768px;
    --bp-lg: 1024px;
    --bp-xl: 1280px;
}
```

```css
.db-totals { display: grid; grid-template-columns: 1fr; gap: var(--space-2); }

@media (min-width: 768px) {
    .db-totals { grid-template-columns: repeat(3, 1fr); }
}
```

### Integración con librería de componentes

`[CONTEXTUAL]` Si usas Material UI / Chakra / Mantine / etc.:
- Envuélvelas en `common/ui/` si necesitas estandarizar sus props.
- Sobreescribe sus tokens con tu `tokens.css`, no overrides específicos de feature.
- No mezcles tus clases BEM con su prop `sx` / `css` en el mismo elemento. Elige un canal de styling por componente.

### Z-index

`[RIGID]` Todos los valores de `z-index` vienen de una pequeña escalera definida en `tokens.css`:

```css
:root {
    --z-base:     0;
    --z-dropdown: 100;
    --z-sticky:   200;
    --z-modal:    300;
    --z-toast:    400;
    --z-tooltip:  500;
}
```

`[RIGID]` `z-index: 9999` aleatorio está prohibido. Es como terminas debuggeando "por qué el modal está detrás del tooltip" a las 2am.

### Accesibilidad básica

`[RIGID]` El color nunca es la única señal de significado. Agrega un ícono, un label, o un patrón.

`[RIGID]` Los elementos interactivos tienen un focus state visible (no `outline: none` sin reemplazarlo).

`[RIGID]` Los touch targets son ≥44×44px.

`[GUIDELINE]` Corre la extensión [WAVE](https://wave.webaim.org/) en cada página nueva antes de mergear.

### Animaciones

`[GUIDELINE]` Mantén las transiciones cortas (≤200ms) y sobre transform/opacity (baratas). Animar propiedades de layout (`width`, `top`) a 60fps es difícil; usualmente innecesario.

```css
.db-card { transition: transform 150ms ease, box-shadow 150ms ease; }
.db-card:hover { transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
```

`[GUIDELINE]` Respeta `prefers-reduced-motion`:

```css
@media (prefers-reduced-motion: reduce) {
    .db-card { transition: none; }
}
```

## Ejemplos

### Mal: estilos globales, valores mágicos, estilos inline

```jsx
<div style={{ padding: 16, background: '#fef2f2', borderRadius: 8 }}>
    <h3 style={{ fontSize: 14, color: '#666' }}>Pendientes</h3>
</div>
```

```css
/* en algún lugar global */
button { background: blue; color: white; }   /* afecta cada botón del planeta */
```

### Bien: scoped, tokenizado, BEM-ish

```jsx
<div className="db-card db-card--low">
    <h3 className="db-card__title">Pendientes</h3>
    <div className="db-card__value">{count}</div>
</div>
```

```css
/* features/dashboard/styles/dashboard.css */
.db-card        { padding: var(--space-4); border-radius: var(--radius-md); background: var(--color-bg); }
.db-card__title { font-size: var(--font-size-sm); color: var(--color-muted); }
.db-card__value { font-size: var(--font-size-xl); font-weight: 600; }
.db-card--low   { background: #fef2f2; }
.db-card--mid   { background: #fef3c7; }
.db-card--high  { background: #d1fae5; }
```

## Excepciones

- **Landing pages de marketing** (one-off, no parte del SPA): elige el stack que matchee el workflow del equipo de marketing. Documenta.
- **Templates de email** (HTML server-rendered): estilos inline requeridos por clientes de mail. Set de reglas totalmente diferente.

## Chequeo rápido

1. ¿Cada clase tiene el prefijo de feature?
2. ¿Algún CSS de feature contiene un selector global (sin prefijo)?
3. ¿Los colores / espaciados / radios vienen de tokens, no valores crudos?
4. ¿Los valores de `z-index` vienen de la escalera, no números aleatorios?
5. ¿Los elementos interactivos tienen focus visible?

Cinco respuestas: sí / no / sí / sí / sí → cumples.
