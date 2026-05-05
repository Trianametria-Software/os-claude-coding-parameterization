# client — Frontend Standards

> Standards for frontend applications: SPAs, dashboards, anything that runs in a browser and talks to a backend.

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable

## What this track covers

You're building a frontend that:

- Runs in the browser (SPA, MPA, mixed).
- Calls a backend over HTTP.
- Manages user-facing state (forms, navigation, async data).
- Renders interactive UI with components.

Default examples are **React + Vite + react-router + Material UI**, because that's the stack the rules were battle-tested on. Most rules generalize to Vue 3, Svelte, Solid, etc. — only the syntax of the examples changes.

## What this track does NOT cover

- **Backend code** → see [`../core/`](../core/).
- **Native mobile** (React Native, Flutter, Swift, Kotlin) — different platform constraints.
- **Server-side rendering frameworks** (Next.js, Nuxt, Remix) — many rules apply, but the project structure rule is partially superseded by the framework's own conventions. Adapt accordingly.

## Index

| #  | Standard | Status | What it answers |
|----|----------|--------|-----------------|
| 01 | [Project Structure](./01-project-structure.md) | Stable | Where do features live? Where do pages live? What's "core"? |
| 02 | [Code Style](./02-code-style.md) | Stable | How do I name components, hooks, files? |
| 03 | [State Management](./03-state-management.md) | Stable | When is local state enough? When do I need a context? Where does data fetching go? |
| 04 | [Network Layer](./04-network-layer.md) | Stable | How do I call the backend? How do I handle errors and loading? |
| 05 | [Styling](./05-styling.md) | Stable | CSS, scoping, naming, tokens. |
| 06 | [Forms & UX](./06-forms-and-ux.md) | Stable | Inputs, validation, feedback toasts, destructive confirmations. |
| 07 | [Git & Docs](./07-git-and-docs.md) | Stable | Commits, changelog, when to bump versions visible to users. |

## Adoption checklist

Your project is `client`-compliant when:

- [ ] Folder structure matches `01`.
- [ ] Naming and file shape match `02`.
- [ ] State lives where `03` says it should.
- [ ] All HTTP calls go through the abstraction described in `04`.
- [ ] Styles follow the conventions in `05`.
- [ ] Forms and UX patterns from `06` are used consistently.
- [ ] Commits and changelog follow `07`.

## Philosophy

Frontend codebases rot faster than backends because the surface area is broader (DOM, routing, async, state, styling, accessibility, performance) and the temptation to introduce a "small" library is constant. These standards push back: **a small, consistent stack used skillfully beats a large, fashionable stack used inconsistently**.

If a rule says "don't add X without justification", it's because the cost of adding it (bundle size, learning curve, future migration) usually outweighs the benefit. The bar is not "is X good?" — the bar is "is X better than the existing tool by enough to justify the cost?".

## How to extend

Same shape as `core/`. Open a PR with `08-something.md`:

```
# 08. <Title>

Version: 0.1.0
Last updated: <date>
Status: Draft
Applies to: <scope>

## Purpose
## The standard
## Examples
## Exceptions
## Quick check
```
