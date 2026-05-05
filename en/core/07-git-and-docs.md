# 07. Git Workflow & Documentation

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable
Applies to: All backend projects.

## Purpose

How code travels from a developer's head to the `main` branch, and what's written down so future humans (and agents) understand decisions that look surprising in the diff.

A good git history reads like a changelog. A good `docs/` folder answers "why is this like this?" without anyone having to ask.

## The standard

### Branching

`[RIGID]` `main` is always deployable. No direct pushes; all changes arrive via PR.

`[RIGID]` Branch naming:

| Prefix | When |
|--------|------|
| `feature/<slug>` | New functionality. |
| `fix/<slug>` | Bug fix. |
| `refactor/<slug>` | Code change with no behavior change. |
| `chore/<slug>` | Tooling, config, deps, docs-only. |
| `hotfix/<slug>` | Branched from `main`, merged back to `main` and the active release branch. |

`[GUIDELINE]` Slug is short, kebab-case, descriptive: `feature/cow-transfer-history`, not `feature/new-stuff`.

`[GUIDELINE]` Branch lifetime: under one week. If a branch has been alive longer, either merge what's done or split it.

### Commit messages

`[RIGID]` Conventional-commits style header:

```
<type>(<scope>?): <subject>

<body>

<footer>
```

Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `build`, `ci`, `revert`.

Subject:
- Imperative mood (`add`, not `added`).
- No trailing period.
- Under 70 characters.

`[GUIDELINE]` The body explains **why**. The diff already shows what.

```
fix(transfers): prevent rebase from orphaning embryos with active transfers

ClivageManager.rebaseFromPayload was deleting embryos before checking
whether any Transfer pointed to them. Result: orphan transfers (status,
dx1, dx2 intact, but embryo_id pointing to a deleted row).

Now rebase fails with 409 if any embryo in scope has an active transfer.
Existing orphans are detected by GET /aws/quality/embryos/orphan-transfers.

Closes #142.
```

`[GUIDELINE]` One logical change per commit. A PR can have many commits, but each commit should pass tests on its own.

### Pull requests

`[RIGID]` Every PR has:
- A title following the same conventional-commit style as commits.
- A description with: what changed, why, how to test, screenshots if UI.
- At least one approving review before merge (relax for solo projects, but a self-review pass after pushing is mandatory).

`[GUIDELINE]` PR template:

```markdown
## Summary
<one paragraph>

## Why
<the real case that triggered this; link to issue/incident>

## Changes
- <bulleted list of meaningful changes>

## How to test
- [ ] <step 1>
- [ ] <step 2>

## Risk / rollback
<what happens if this is wrong; how to roll back>
```

`[RIGID]` PRs that touch a documented standard also touch `docs/decisions/` if the change is non-trivial. See "Decision records" below.

### Versioning

`[CONTEXTUAL]` Backend services use **calendar versioning** (`2026.05.04`) or **semver** (`1.4.2`):
- Calendar: most projects. Easier to reason about; "this is the May 4 version".
- Semver: libraries, public APIs with paying consumers.

Pick one and stick with it.

`[GUIDELINE]` `package.json` `version` is bumped on each merge to `main` that ships user-visible changes. Internal refactors don't need a bump.

### Tags and releases

`[GUIDELINE]` Tag every production deploy: `git tag v2026.05.04` (or `v1.4.2`). Tags are cheap; missing a tag in a post-mortem is expensive.

### Documentation

`[RIGID]` Every project has these docs at minimum:

```
README.md                  ← what is this, how do I run it, who owns it
CLAUDE.md                  ← agent-specific notes
docs/
├── architecture.md        ← high-level shape and decisions
├── deployment.md          ← how it gets to production
├── runbooks/              ← operational procedures
│   ├── restore.md
│   ├── rotate-jwt.md
│   └── ...
├── decisions/             ← architectural decision records (ADRs)
│   ├── 001-postgres.md
│   ├── 002-jwt-cookies.md
│   └── ...
└── api/                   ← API contract details (if not auto-generated)
```

`[RIGID]` `README.md` answers, in this order:
1. What is this project.
2. Stack and major dependencies.
3. How to run it locally (`npm install && npm run dev`).
4. How to run tests.
5. How to deploy (or a link to `docs/deployment.md`).
6. Who maintains it.

`[GUIDELINE]` Keep `README.md` under 200 lines. Anything longer goes into `docs/`.

### Decision records (`docs/decisions/`)

`[RIGID]` Every architectural decision that took more than a 5-minute discussion is recorded as an ADR. Format:

```markdown
# 001. Use Postgres as primary database

Date: 2026-05-04
Status: Accepted

## Context
What were we trying to decide; what alternatives existed.

## Decision
What we picked.

## Consequences
What this enables. What this forecloses. What we'll regret in 2 years if we change.
```

`[RIGID]` ADRs are append-only. To change a decision, write a new ADR that references and supersedes the old one (`Status: Superseded by 014`).

`[GUIDELINE]` Numbering: `NNN-kebab-slug.md` starting at `001`. Padding to 3 digits keeps them sorted forever.

### Comments in code as a doc surface

(See `02-code-style.md` for the full rule.) Comments are reserved for **why**, not **what**. If you find yourself writing a long comment, ask whether the right home is an ADR or a runbook instead.

### CHANGELOG

`[CONTEXTUAL]` User-visible products (dashboards, CLIs with end-users) maintain a `CHANGELOG.md`. Internal services usually don't — git log is the changelog.

`[GUIDELINE]` Format: [Keep a Changelog](https://keepachangelog.com/) with sections `Added`, `Changed`, `Fixed`, `Deprecated`, `Removed`, `Security`.

### Issue tracker

`[GUIDELINE]` Every bug fix references an issue (`Closes #123`). Helps cross-link incidents to fixes years later.

`[GUIDELINE]` Issues are written in user-impact language ("X is broken when Y"), not implementation language ("the foo module needs a bar"). Implementation belongs in the PR.

## Examples

### Good: a clean PR

**Branch**: `fix/orphan-transfers`

**Commits**:
1. `fix(transfers): prevent rebase from orphaning embryos with active transfers`
2. `feat(quality): add /aws/quality/embryos/orphan-transfers endpoint`
3. `test(transfers): cover rebase guard against active transfers`
4. `docs(decisions): add ADR-014 for embryo lifecycle invariants`

**PR title**: `fix(transfers): prevent embryo orphaning during rebase`

**PR body**:
```
## Summary
Adds a guard in ClivageManager.rebaseFromPayload that fails with 409
when any embryo in scope has an active Transfer. Adds a diagnostic
endpoint to detect existing orphans.

## Why
Production incident #142: 58 transfers ended up with non-existent
embryo_id, breaking the historical timeline view.

## Changes
- Manager: pre-check active transfers before delete-recreate.
- New route: GET /aws/quality/embryos/orphan-transfers.
- Test: 4 cases covering the new guard.
- ADR-014: embryo lifecycle invariants.

## How to test
- [ ] POST a rebase that would orphan a transfer → 409.
- [ ] POST a rebase that would not → 200.
- [ ] GET /aws/quality/embryos/orphan-transfers → list of existing orphans.

## Risk / rollback
Risk: a legitimate rebase might be blocked. Mitigation: ADR documents
the override path. Rollback: revert this commit; orphan detection
remains usable.
```

### Bad: opaque commit, no context

```
update stuff
```

In six months, the dev who needs to understand this commit has no choice but to read the diff line-by-line and guess.

## Exceptions

- **Solo prototypes** (the dev is the only consumer): skip the PR review requirement; keep the commit-message discipline.
- **Spike branches**: messy commits permitted, but rebase or squash before merging into `main`.

## Quick check

1. Is `main` always deployable?
2. Does every commit message start with a type and an imperative subject?
3. Does the project have a `README` that answers the six questions above?
4. Does the project have a `docs/decisions/` with at least one ADR?
5. Are runbooks for restore and credential rotation written down?

Five yeses → your future self will thank present you.
