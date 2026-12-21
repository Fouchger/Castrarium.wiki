# Project Board

Board: https://github.com/users/Fouchger/projects/11 (public)

## Fields

- **Status** — `Backlog`, `In Progress`, `In Review`, `Closed`, `Blocked`
- **Phase** — `Phase 0` … `Phase 10`
- **Priority** — `P0`, `P1`, `P2`, `P3`
- **Compliance-sensitive** — `Yes`, `No`
- **Roadmap Status** — `Proposed`, `Planned`, `Ready`, `Needs Owner`, `In Progress`, `Blocked`, `In Review`, `Done`
- **Castrarium ID** — free-text identifier for cross-referencing the item in planning docs

Keep these fields up to date as work progresses — they're what the board's views and automation rely on.

## Rules

- **All fields must be completed when the issue is created.** Enforced by the **Task** issue form (required dropdowns for Phase, Priority, Compliance-sensitive, Roadmap Status, Castrarium ID) — blank issues are disabled, so there's no way to create an issue without answering them.
- **A task must be assigned to a developer when work on it starts.** An issue should not sit in `In Progress` without an assignee.

## How this is enforced (CI)

Project v2 boards have no native "item edited" trigger for GitHub Actions, so enforcement is split between GitHub's built-in board automation and repo workflows:

| Mechanism | What it does |
|---|---|
| Board workflow: **Auto-add to project** (built-in, on) | Adds every new issue to the board automatically |
| Board workflow: **Item added to project** (built-in — enable, set Status → Backlog) | Gives every new item a default Status |
| Board workflow: **Item closed** / **Pull request merged** (built-in — enable, set Status → Closed) | Closing the issue (via squash-merge + `Closes #N`) also closes it on the board |
| Repo workflow `populate-project-fields.yml` (on `issues: opened`) | Reads the Task form's answers and writes Phase / Priority / Compliance-sensitive / Roadmap Status / Castrarium ID straight into the board fields — no manual step, no way to leave them blank |
| Repo workflow `check-unassigned-in-progress.yml` (scheduled, every 15 min) | Flags (comment + `needs-assignee` label) any item sitting In Progress with no assignee. Advisory only — it doesn't revert the status, so it won't fight an admin override |

The built-in board workflows (the "Auto-add to project" / "Item added to project" / "Item closed" / "Pull request merged" toggles) are configured in the board's [Workflows panel](https://github.com/users/Fouchger/projects/11/workflows) — GitHub exposes no API to set these, so they're managed by hand there, not in a repo file.

The two repo workflows need a classic PAT (scopes `repo` + `project`) stored as the `ADD_TO_PROJECT_PAT` repository secret, because the default Actions token can't write to a personal (non-org) Project board.
