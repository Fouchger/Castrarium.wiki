# Project Board

Board: https://github.com/users/Fouchger/projects/11 (public)

New issues are added automatically via the `add-issue-to-project` workflow.

## Fields

- **Status** — `Backlog`, `In Progress`, `In Review`, `Closed`, `Blocked`
- **Phase** — `Phase 0` … `Phase 10`
- **Priority** — `P0`, `P1`, `P2`, `P3`
- **Compliance-sensitive** — `Yes`, `No`
- **Roadmap Status** — `Proposed`, `Planned`, `Ready`, `Needs Owner`, `In Progress`, `Blocked`, `In Review`, `Done`
- **Castrarium ID** — free-text identifier for cross-referencing the item in planning docs

Keep these fields up to date as work progresses — they're what the board's views and automation rely on.

## Rules

- **All fields must be completed when the issue is created** — Status, Phase, Priority, Compliance-sensitive, Roadmap Status, and Castrarium ID must all be set at creation time, not left blank for later.
- **A task must be assigned to a developer when work on it starts** — an issue cannot sit in `In Progress` without an assignee. Assign the developer first, then move the Status.
