# client — Estándares de Frontend

> Estándares para aplicaciones frontend: SPAs, dashboards, cualquier cosa que corra en un navegador y le hable a un backend.

Versión: 1.0.0
Última actualización: 2026-05-05
Estado: Estable

## Qué cubre este track

Estás construyendo un frontend que:

- Corre en el navegador (SPA, MPA, mixto).
- Llama a un backend por HTTP.
- Maneja estado de cara al usuario (formularios, navegación, datos asíncronos).
- Renderiza UI interactiva con componentes.

Los ejemplos por defecto son **React + Vite + react-router + Material UI**, porque ese es el stack en el que las reglas se probaron. La mayoría de las reglas generalizan a Vue 3, Svelte, Solid, etc. — solo cambia la sintaxis de los ejemplos.

## Qué NO cubre este track

- **Código backend** → ver [`../core/`](../core/).
- **Móvil nativo** (React Native, Flutter, Swift, Kotlin) — restricciones de plataforma distintas.
- **Frameworks con SSR** (Next.js, Nuxt, Remix) — muchas reglas aplican, pero la regla de estructura de proyecto la sustituyen parcialmente las convenciones del framework. Adapta.

## Índice

| #  | Estándar | Estado | Qué responde |
|----|----------|--------|--------------|
| 01 | [Estructura del Proyecto](./01-project-structure.md) | Estable | ¿Dónde viven las features? ¿Las pages? ¿Qué es "core"? |
| 02 | [Estilo de Código](./02-code-style.md) | Estable | ¿Cómo nombro componentes, hooks, archivos? |
| 03 | [Manejo de Estado](./03-state-management.md) | Estable | ¿Cuándo basta estado local? ¿Cuándo necesito un context? ¿Dónde va el data fetching? |
| 04 | [Capa de Red](./04-network-layer.md) | Estable | ¿Cómo llamo al backend? ¿Cómo manejo errores y loading? |
| 05 | [Estilos](./05-styling.md) | Estable | CSS, scoping, nombrado, tokens. |
| 06 | [Formularios y UX](./06-forms-and-ux.md) | Estable | Inputs, validación, feedback con toasts, confirmaciones destructivas. |
| 07 | [Git y Docs](./07-git-and-docs.md) | Estable | Commits, changelog, cuándo subir versiones visibles al usuario. |

## Checklist de adopción

Tu proyecto cumple `client` cuando:

- [ ] La estructura de carpetas matchea `01`.
- [ ] El nombrado y forma de archivos matchean `02`.
- [ ] El estado vive donde dice `03`.
- [ ] Todas las llamadas HTTP pasan por la abstracción descrita en `04`.
- [ ] Los estilos siguen las convenciones de `05`.
- [ ] Los patrones de formularios y UX de `06` se usan consistentemente.
- [ ] Commits y changelog siguen `07`.

## Filosofía

Los codebases frontend se descomponen más rápido que los backend porque la superficie es más amplia (DOM, ruteo, async, estado, estilos, accesibilidad, performance) y la tentación de meter una librería "pequeña" es constante. Estos estándares empujan en sentido contrario: **un stack pequeño y consistente usado con destreza le gana a un stack grande y de moda usado inconsistentemente**.

Si una regla dice "no agregues X sin justificación", es porque el costo de agregarlo (tamaño de bundle, curva de aprendizaje, migración futura) usualmente pesa más que el beneficio. La barra no es "¿X es bueno?" — la barra es "¿X es lo suficientemente mejor que la herramienta existente como para justificar el costo?".

## Cómo extender

Misma forma que `core/`. Abre un PR con `08-algo.md`:

```
# 08. <Título>

Versión: 0.1.0
Última actualización: <fecha>
Estado: Borrador
Aplica a: <alcance>

## Propósito
## El estándar
## Ejemplos
## Excepciones
## Chequeo rápido
```
