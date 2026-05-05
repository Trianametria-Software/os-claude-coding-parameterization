# Claude Coding Standards — English

This is the English version of the standards. Spanish lives in [`../es/`](../es/).

## Pick your track

| Track | When to use it |
|-------|----------------|
| [**core**](./core/) | Backend services, APIs, workers, anything with a database. Default examples are Node.js + Express + Sequelize, but the rules generalize to FastAPI, Spring, Rails, etc. |
| [**client**](./client/) | Frontend apps. Default examples are React + Vite + react-router, but the rules generalize to Vue, Svelte, Solid, etc. |

A full-stack project uses both. Each track is independent and versioned separately.

## How to read each document

Every document follows the same shape:

1. **Purpose** — one paragraph: why this rule set exists.
2. **The standard** — numbered rules. Each carries a label.
3. **Examples** — bad vs good, real code.
4. **Exceptions** — where the rule bends.
5. **Quick check** — a one-line self-test before you commit.

## Rule labels (recap)

| Label | What it means |
|-------|---------------|
| `[RIGID]` | Universal. Breaking it requires a written exception in `docs/decisions/`. |
| `[CONTEXTUAL]` | Default applies; deviate with documented reason. |
| `[GUIDELINE]` | Recommended; deviate freely but expect questions in code review. |

When in doubt, **context wins over rule**. Escalate via PR if a `[RIGID]` rule keeps misfiring.

## Maintainer

Sebastian Triana Martinez — [@sebastiantrianamartinez](https://github.com/sebastiantrianamartinez)
