# 07. Git Workflow & Documentation

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All frontend SPA projects.

## Purpose

Same as `core/07-git-and-docs.md`, plus the frontend-specific bits: changelog visible to end-users, version display in the UI, dependency hygiene.

## The standard

### Branching, commits, PRs

Identical rules to the backend track. See `core/07-git-and-docs.md`. Summary:

- `main` is always deployable.
- Branch prefixes: `feature/`, `fix/`, `refactor/`, `chore/`, `hotfix/`.
- Conventional-commit subject (`feat(dashboard): add KPI funnel chart`).
- PR template covers: summary, why, changes, how to test, risk/rollback.

### Project-specific commit scopes

`[GUIDELINE]` Use the feature folder name as the scope:

```
feat(dashboard): add KPI funnel chart
fix(transfers): handle empty dx2 in pending list
refactor(auth): extract token expiry check to useAuthExpiry
chore(deps): bump react-router to 7.11.1
```

`[GUIDELINE]` `release:` is a meta-scope for multi-feature releases:

```
release: dp1.4 — dashboard funnel + transfers DX
```

Body groups changes by module:

```
release: dp1.4 — dashboard funnel + transfers DX

dashboard:
- new funnel chart with stage breakdown
- KPI cards re-styled

transfers:
- DX1/DX2 inline edit
- empty-state when no pending transfers

fixes:
- recipient search no longer crashes on empty input
```

### Versioning

`[CONTEXTUAL]` Two common schemes for SPAs:

**Scheme A — Product version (`dp1.4`, `dp2.0`)**:
- Visible to users in the app footer.
- Communicates progress in product terms.
- Bump `Y` for visible feature releases, `X` for major redesigns.

**Scheme B — Calendar version (`2026.05.04`)**:
- Always corresponds to a deploy date.
- Easy to map "what was live on this day".

Pick one, declare it in `package.json`, show it somewhere in the UI.

### CHANGELOG (user-facing)

`[RIGID]` SPAs that have end-users (not internal tools) maintain a user-facing changelog accessible from the UI (e.g., a footer link or a "What's new" panel).

`[GUIDELINE]` Recommended location: `src/features/footer/changelog.js` as a JS array, rendered by a `<Changelog />` component:

```js
// src/features/footer/changelog.js
export const CHANGELOG = [
    {
        version: 'dp1.4',
        date: '2026-05-05',
        notes: [
            { type: 'feature',     text: 'New KPI funnel chart on dashboard' },
            { type: 'improvement', text: 'Faster recipient search' },
            { type: 'fix',         text: 'Empty DX2 no longer breaks pending list' },
        ],
    },
    {
        version: 'dp1.3',
        date: '2026-04-22',
        notes: [
            { type: 'feature', text: 'Inline DX1/DX2 editing on transfers' },
        ],
    },
];
```

`[RIGID]` `type` is one of:
- `feature` — new functionality.
- `improvement` — enhancement to existing functionality.
- `fix` — bug fix.
- `breaking` — user-visible breaking change. Highlight prominently.

`[RIGID]` Notes are written in **end-user language**, not dev language:

```
Bad:  "added pending.incoming.dx1 to KPI payload"
Good: "New cards on dashboard show transfers due for DX in the next week"
```

`[GUIDELINE]` New entries go at the **top** of the array. Never reorder past entries.

`[GUIDELINE]` A commit that touches code AND changelog is a single commit, not two. The changelog entry travels with the change.

### Release process

`[GUIDELINE]` Release checklist (one PR or one commit per release):

- [ ] Version bumped in `package.json`.
- [ ] Changelog entry added at the top of the array.
- [ ] Commit subject matches: `release: <version> — <short title>`.
- [ ] Optional: tag pushed (`git tag v1.4.0 && git push --tags`).
- [ ] Deploy.
- [ ] Smoke-test the deployed app.

### README for SPAs

`[RIGID]` `README.md` answers:

1. What this app does (1-2 sentences).
2. Stack (`React 19 + Vite 7 + react-router 7 + Material UI`).
3. How to run locally:
   ```bash
   npm install
   npm run dev
   ```
4. How to run tests / lint.
5. How to build for production.
6. Where the deployed app lives (URL, environments).
7. Who maintains it.

### Dependency discipline

`[RIGID]` New dependencies require justification in the PR description:
- Which problem it solves.
- Why no existing tool fits.
- Bundle size impact (use [bundlephobia.com](https://bundlephobia.com)).
- Maintenance status (last release, open issues).

`[RIGID]` Forbidden additions without strong justification:
- Another HTTP client (you have one).
- Another state library (you have the per-feature provider).
- Another toast library (`react-hot-toast` or equivalent already there).
- Another date library (use native `Date` and small helpers; only Day.js if formatting needs are heavy).
- Another CSS framework (you have your conventions).

`[GUIDELINE]` Run `npm outdated` quarterly. Bump within a major version freely; major-version bumps go in their own PR with a test pass.

### Lockfile

`[RIGID]` `package-lock.json` (or `yarn.lock`, `pnpm-lock.yaml`) is committed. Never delete it to "fix" a problem — that just hides the problem.

### Decision records

`[RIGID]` Architectural decisions that took more than a 5-minute discussion get an ADR in `docs/decisions/NNN-<slug>.md`. Same shape as the backend track. Examples:

- `001-react-vs-vue.md`
- `002-no-redux.md`
- `003-plain-css.md`
- `004-session-cookies-not-localstorage.md`

Future devs (and agents) need to understand *why* you didn't pick the more popular option.

## Examples

### Bad: changelog with dev-speak

```js
{ version: '1.4', notes: [
    { type: 'feature', text: 'refactored useTransferContext to expose refetchAll' },
    { type: 'fix', text: 'fixed null reference in DxBadge.jsx:42' },
]}
```

A user reading "What's new" will close the panel. None of this means anything to them.

### Good: changelog speaks to users

```js
{ version: 'dp1.4', date: '2026-05-05', notes: [
    { type: 'feature', text: 'New KPI funnel chart on the dashboard' },
    { type: 'improvement', text: 'Pending transfers list refreshes after each DX update' },
    { type: 'fix', text: 'DX badge no longer shows blank when only DX2 is set' },
]}
```

## Exceptions

- **Internal-only tools** (no end-users): skip the user-facing changelog. Use git log.
- **Open-source libraries**: follow [Keep a Changelog](https://keepachangelog.com/) at the repo root, not in the UI.

## Quick check

1. Does the project have a `CHANGELOG` (in code, JSON, or `.md`) visible to users?
2. Is each entry written in user language?
3. Are commit subjects scoped by feature?
4. Is the version bumped on every user-visible release?
5. Is `package-lock.json` committed?
6. Are new dependencies justified in their PR?

Six yeses → you're compliant.
