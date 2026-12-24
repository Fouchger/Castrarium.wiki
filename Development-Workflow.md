# Development Workflow

## Branching model

- `main` — production branch. Only ever updated by promoting `dev`. No other branch may be merged into `main`; this is enforced by CI (`enforce-main-source` check).
- `dev` — default branch and development integration branch. All feature/fix work merges here first.
- All development happens on a separate branch cut from `dev` (e.g. `feature/x`, `fix/y`), never committed to `dev` or `main` directly.

Flow: `feature/*` → PR into `dev` → PR from `dev` → `main`.

## Pull requests

- Every PR must target `dev` (or, for a release promotion, `main` from `dev` only).
- Every PR must be linked to at least one issue (e.g. `Closes #123` in the description). Enforced by CI (`require-linked-issue` check).
- @Fouchger is the sole administrator and must approve every PR before it can be merged (CODEOWNERS review required) — branch protection requires 1 approving review on both `dev` and `main`, which an admin can bypass with the "merge without waiting" checkbox when they are both the author and the approver.
- **`dev`-targeted PRs always use squash and merge** — `dev` requires a linear history, so a merge commit isn't an option there. **`main`-targeted (promotion) PRs always use "Create a merge commit"**, never squash, so the individual commits being promoted stay visible on `main`; `main` doesn't require a linear history, which is what makes this possible. Rebase merging is disabled at the repo level for both.
- Branches are deleted automatically after merge.

## Releases (promoting `dev` to `main`)

Promoting isn't just a PR: each promotion also gets a git tag and a GitHub Release, created manually (no CI workflow does this automatically):

1. Open a tracking issue (Phase 1, e.g. "Promote dev to main: vX.Y.Z") listing every PR merged into `dev` since the last promotion.
2. Open the promotion PR itself: base `main`, head `dev`, body `Closes #<tracking-issue>` plus the same PR list.
3. Once merged (merge commit, per above), manually close the tracking issue (`main` isn't the default branch, so `Closes #N` doesn't auto-fire) and `gh release create vX.Y.Z --target main` with notes covering every promoted PR.
4. `sync-dev-after-release.yml` then fast-forwards `dev` to match `main` automatically.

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
