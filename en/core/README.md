# core — Backend Standards

> Standards for backend services: APIs, workers, ETL jobs, anything that runs server-side and touches a database, an HTTP boundary, or user data.

Version: 1.0.0
Last updated: 2026-05-05
Status: Stable

## What this track covers

You're building a service that:

- Exposes HTTP endpoints (REST, RPC) or background jobs.
- Reads and writes a database.
- Handles authentication, authorization, and user data.
- Needs to be deployable, debuggable, and survive a developer turnover.

If that's you, this track is for you. Default examples are Node.js + Express + Sequelize + Postgres because that's the stack the rules were battle-tested on, but every rule generalizes.

## What this track does NOT cover

- **Frontend code** → see [`../client/`](../client/).
- **Infrastructure as code** (Terraform, Kubernetes manifests) — out of scope for v1.
- **ML training pipelines** — different shape entirely.

## Index

| #  | Standard | Status | What it answers |
|----|----------|--------|-----------------|
| 01 | [Project Structure](./01-project-structure.md) | Stable | Where does each kind of code live? Which folders import which? |
| 02 | [Code Style](./02-code-style.md) | Stable | How do I name things? What goes in what order inside a file? |
| 03 | [Data Layer](./03-data-layer.md) | Stable | How do I model the database? How do I query safely? |
| 04 | [API Contract](./04-api-contract.md) | Stable | What shape do my responses take? How do I version endpoints? |
| 05 | [Security](./05-security.md) | Stable | What do I redact? How do I store secrets? How do tokens work? |
| 06 | [Operations](./06-operations.md) | Stable | How do I deploy, log, back up, and recover? |
| 07 | [Git & Docs](./07-git-and-docs.md) | Stable | What does a good commit look like? Where do decisions live? |

## Adoption checklist

Your project is `core`-compliant when:

- [ ] Folder structure matches `01`.
- [ ] Naming and file shape match `02`.
- [ ] Database access goes through the layer described in `03`.
- [ ] Every endpoint returns one of the shapes in `04`.
- [ ] Secrets, tokens, and PII are handled per `05`.
- [ ] You can answer "how do I deploy this?" and "how do I restore a backup?" per `06`.
- [ ] Commits and decision records follow `07`.

You're allowed exceptions, but each one needs a one-paragraph note in `docs/decisions/`.

## Why these rules exist

Every `[RIGID]` rule is here because someone got bitten by the absence of it. We don't add rules speculatively. If you read one and think "this is overkill", the doc usually explains the bug it prevents in the **Exceptions** section.

## How to extend

Found a missing standard? Open a PR adding `08-something.md` with the same shape:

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

Mark it `Draft` until at least two projects have used it in production for a month.
