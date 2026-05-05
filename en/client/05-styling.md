# 05. Styling

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

How CSS is written, scoped, and named. The goal: a stylesheet you can read six months from now and immediately know which feature it belongs to, what it controls, and how to extend it without breaking three others.

## The standard

### CSS strategy

`[RIGID]` **Plain CSS files** scoped per feature. No CSS-in-JS, no Tailwind, no styled-components, no Emotion.

Reasons:
- Plain CSS works in every tool (devtools, IDE, the browser, agents).
- Lower learning curve for newcomers.
- Smaller bundle (no runtime).
- The conventions in this doc do most of what utility/CSS-in-JS frameworks promise (scoping, predictability) without their cost.

`[CONTEXTUAL]` If your project already uses Tailwind or styled-components, **don't migrate**. Apply the spirit of these rules within your existing tool. The rules below are written for plain CSS but the principles (per-feature scoping, BEM naming, no global selectors) translate.

### File location

`[RIGID]` Feature CSS lives in `features/<feature>/styles/<name>.css`. The layout file imports it once at the top:

```jsx
// features/dashboard/layouts/dashboard.jsx
import './styles/dashboard.css';
```

`[GUIDELINE]` One CSS file per logical block. `dashboard.css` covers the dashboard layout. Big features may split: `dashboard-totals.css`, `dashboard-funnel.css`.

### Naming (BEM-ish with feature prefix)

`[RIGID]` Every class starts with a **feature prefix** of 2-3 letters:

| Feature | Prefix |
|---------|--------|
| `dashboard` | `db-` |
| `transfers` | `tr-` |
| `cows` | `cw-` |
| `auth` | `au-` |
| `common/ui` | `ui-` |

`[RIGID]` Within a feature, use BEM-like structure:

```
<prefix>-<block>                  e.g. db-card
<prefix>-<block>__<element>       e.g. db-card__title
<prefix>-<block>--<modifier>      e.g. db-card--active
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

`[RIGID]` Global selectors (`button { ... }`, `.button { ... }` without a prefix) are forbidden inside feature CSS. They'll bleed into other features.

### Variants by state

`[RIGID]` Variants (urgency levels, status, sizes) are sibling **modifier classes** on the same block:

```css
.db-card--low   { background: #fef2f2; }
.db-card--mid   { background: #fef3c7; }
.db-card--high  { background: #d1fae5; }
```

Use:

```jsx
<div className={`db-card db-card--${level}`}>...</div>
```

### Dynamic colors / values

`[RIGID]` When the value is computed in JS (theme color, chart band), pass it as a CSS custom property:

```jsx
<div className="db-card" style={{ '--accent': computedColor }}>...</div>
```

```css
.db-card { background: var(--accent, #fff); border-color: var(--accent, #ddd); }
```

`[RIGID]` Inline `style` is **only** for variables and dynamic values. Never for static styles ("just put `color: red`"). Static styles go in the CSS file.

### Tokens / variables

`[RIGID]` Global design tokens (color palette, spacing scale, typography scale) live in one file: `src/global/tokens.css`. Imported once in `app.jsx`:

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

`[RIGID]` Feature CSS uses these tokens, not raw values:

```css
/* Bad */
.db-card { padding: 16px; color: #1f2937; }

/* Good */
.db-card { padding: var(--space-4); color: var(--color-text); }
```

### Responsive design

`[GUIDELINE]` Mobile-first: write the mobile styles, then add `@media (min-width: ...)` for larger screens.

`[GUIDELINE]` Standard breakpoints (define once in `tokens.css`):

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

### Component library integration

`[CONTEXTUAL]` If you use Material UI / Chakra / Mantine / etc.:
- Wrap their components in `common/ui/` if you need to standardize their props.
- Override their tokens with your `tokens.css`, not feature-specific overrides.
- Don't mix your BEM classes with their `sx` / `css` prop on the same element. Pick one styling channel per component.

### Z-index

`[RIGID]` All `z-index` values come from a small ladder defined in `tokens.css`:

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

`[RIGID]` Random `z-index: 9999` is forbidden. It's how you end up debugging "why is the modal behind the tooltip" at 2am.

### Accessibility basics

`[RIGID]` Color is never the only signal of meaning. Add an icon, a label, or a pattern.

`[RIGID]` Interactive elements have a visible focus state (don't `outline: none` without replacing it).

`[RIGID]` Touch targets are ≥44×44px.

`[GUIDELINE]` Run the [WAVE](https://wave.webaim.org/) extension on each new page before merging.

### Animations

`[GUIDELINE]` Keep transitions short (≤200ms) and on transform/opacity (cheap). Animating layout properties (`width`, `top`) at 60fps is hard; usually unnecessary.

```css
.db-card { transition: transform 150ms ease, box-shadow 150ms ease; }
.db-card:hover { transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
```

`[GUIDELINE]` Respect `prefers-reduced-motion`:

```css
@media (prefers-reduced-motion: reduce) {
    .db-card { transition: none; }
}
```

## Examples

### Bad: global styles, magic values, inline styles

```jsx
<div style={{ padding: 16, background: '#fef2f2', borderRadius: 8 }}>
    <h3 style={{ fontSize: 14, color: '#666' }}>Pending</h3>
</div>
```

```css
/* somewhere global */
button { background: blue; color: white; }   /* affects every button on the planet */
```

### Good: scoped, tokenized, BEM-ish

```jsx
<div className="db-card db-card--low">
    <h3 className="db-card__title">Pending</h3>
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

## Exceptions

- **Marketing landing pages** (one-off, not part of the SPA): pick whatever stack matches the marketing team's workflow. Document.
- **Email templates** (server-rendered HTML emails): inline styles required by mail clients. Different ruleset entirely.

## Quick check

1. Is every class prefixed with the feature prefix?
2. Does any feature CSS contain a global selector (no prefix)?
3. Are colors / spacing / radii coming from tokens, not raw values?
4. Are `z-index` values from the ladder, not random numbers?
5. Are interactive elements focus-visible?

Five answers: yes / no / yes / yes / yes → you're compliant.
