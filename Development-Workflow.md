# Development Workflow

## Branching model

- `main` — production branch. Only ever updated by promoting `dev`. No other branch may be merged into `main`; this is enforced by CI (`enforce-main-source` check).
- `dev` — default branch and development integration branch. All feature/fix work merges here first.
- All development happens on a separate branch cut from `dev` (e.g. `feature/x`, `fix/y`), never committed to `dev` or `main` directly.

Flow: `feature/*` → PR into `dev` → PR from `dev` → `main`.

## Pull requests

- Every PR must target `dev` (or, for a release promotion, `main` from `dev` only).
- Every PR must be linked to at least one issue (e.g. `Closes #123` in the description). Enforced by CI (`require-linked-issue` check).
- @Fouchger is the sole administrator and must approve every PR before it can be merged (CODEOWNERS review required).
- All merges use **squash and merge**. Other merge strategies are disabled at the repo level.
- Branches are deleted automatically after merge.

## Required CI checks

Both `dev` and `main` require these checks to pass before merge:

| Check | Purpose |
|---|---|
| `build` | Docker image builds successfully |
| `enforce-main-source` | Blocks PRs into `main` unless the source is `dev` |
| `require-linked-issue` | Blocks PRs with no linked issue |

## Docker

The project ships as a Docker image. CI builds the image on every PR and pushes it to `ghcr.io/fouchger/castrarium` on pushes to `dev` (tag `dev`) and `main` (tag `latest`).

## Issues and the project board

Every new issue is automatically added to the [project board](https://github.com/users/Fouchger/projects/11). See [Project Board](Project-Board) for field definitions.
