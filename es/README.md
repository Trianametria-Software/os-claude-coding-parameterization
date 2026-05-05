# Claude Coding Standards — Español

Esta es la versión en español de los estándares. La versión en inglés vive en [`../en/`](../en/).

## Elige tu track

| Track | Cuándo usarlo |
|-------|---------------|
| [**core**](./core/) | Servicios backend, APIs, workers, cualquier cosa con base de datos. Los ejemplos por defecto son Node.js + Express + Sequelize, pero las reglas generalizan a FastAPI, Spring, Rails, etc. |
| [**client**](./client/) | Apps frontend. Los ejemplos por defecto son React + Vite + react-router, pero las reglas generalizan a Vue, Svelte, Solid, etc. |

Un proyecto full-stack usa ambos. Cada track es independiente y se versiona por separado.

## Cómo leer cada documento

Cada documento sigue la misma estructura:

1. **Propósito** — un párrafo: por qué existe este conjunto de reglas.
2. **El estándar** — reglas numeradas. Cada una con su etiqueta.
3. **Ejemplos** — malo vs bueno, código real.
4. **Excepciones** — dónde la regla se dobla.
5. **Chequeo rápido** — un auto-test de una línea antes de hacer commit.

## Etiquetas de reglas (resumen)

| Etiqueta | Qué significa |
|----------|---------------|
| `[RIGID]` | Universal. Romperla requiere una excepción escrita en `docs/decisions/`. |
| `[CONTEXTUAL]` | Aplica el default; desvíate con razón documentada. |
| `[GUIDELINE]` | Recomendada; desvíate libremente pero espera preguntas en code review. |

Cuando dudes, **el contexto le gana a la regla**. Escala vía PR si una regla `[RIGID]` no encaja en tu caso.

## Mantenedor

Sebastian Triana Martinez — [@sebastiantrianamartinez](https://github.com/sebastiantrianamartinez)
