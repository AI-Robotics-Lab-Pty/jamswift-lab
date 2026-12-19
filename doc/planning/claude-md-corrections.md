# Instruction File Corrections (Decision D1)

Decision D1 / [ADR-0006](../architecture/adr/0006-main-only-owner-operated-git.md):
`main` is the only development branch and the Project Owner performs all Git and
GitHub writes. Several instruction files still describe feature branches and
pull requests.

## Applied

`jamswift-lab/CLAUDE.md` (owner-approved targeted edits):

| Before | After |
|---|---|
| "Work on feature branches." / "Never commit or push directly to main." | Develop on `main` only; the Project Owner performs all Git and GitHub write operations. |
| "ChatGPT: … GitHub issues …" | "… drafts GitHub issues (the owner creates them) …" |
| Workflow step "Prepare a pull request." | "Prepare a checkpoint with a suggested commit message for the owner." |
| — | MASTER-01 may coordinate the four repositories. |
| Current milestone / Known technical considerations | Updated to the current state (mock integration implemented; ROS 2 adapter pending). |

## Proposed, not applied

These files are not edited by assistants now. The owner applies the changes or
approves them later.

### `jamswift-lab/doc/LOCAL_FIRST_WORKFLOW.md` (owner draft, LAB-02)

Kept unchanged on purpose. Suggested replacements:

| Line (current text) | Proposed text |
|---|---|
| Roles table, Claude Code: "Approved issue and feature branch only; no automatic merge" | "Approved issue only; works on `main`; no Git or GitHub writes" |
| Roles table, ChatGPT: "… issues, documentation and acceptance criteria" | "… issue drafts (the owner creates issues), documentation and acceptance criteria" |
| Step 1: "Create or reuse an approved feature branch; never commit directly to main. Preserve existing work." | "Work on `main`. Preserve existing and uncommitted work. The owner commits each checkpoint." |
| Step 5: "Prepare a pull request with issue reference, changes, test evidence, risks, and remaining work. Use Conventional Commits." | "Prepare a checkpoint report with issue reference, changes, test evidence, risks, remaining work and a suggested Conventional Commit message." |
| Step 6: "The owner reviews and validates code. No merge, issue closure, status changes, or release without approval." | "The owner reviews, validates and commits. No issue closure, status change or release without the owner." |

### `jamswift-robot-bridge/claude.md` and `jamswift-robotics/claude.md`

Blocked until the owner resolves the `feature/normalize-claude-filename` branch
in each repository (rename to `CLAUDE.md`). Apply after that, in one owner
commit per repository:

| File | Current text | Proposed text |
|---|---|---|
| Bridge, workflow step 3 | "Create or reuse the issue's dedicated feature branch. Never edit or push directly to main; preserve unrelated and uncommitted work." | "Work on `main`; preserve unrelated and uncommitted work. The Project Owner performs all Git and GitHub writes." |
| Bridge, workflow step 6 | "… Use Conventional Commits and prepare a PR linked to the issue." | "… Prepare a checkpoint with a suggested Conventional Commit message referencing the issue." |
| Bridge, Sprint 01 | BR-01 described with feature branch and PR | Note that BR-01 is implemented on `main` per D1. |
| Robotics, workflow step 3 | "Use a dedicated feature branch. Never edit or push directly to main; preserve unrelated and uncommitted work." | "Work on `main`; preserve unrelated and uncommitted work. The Project Owner performs all Git and GitHub writes." |
| Robotics, workflow step 6 | "… use Conventional Commits and prepare a PR referencing the issue." | "… prepare a checkpoint with a suggested Conventional Commit message referencing the issue." |
| Both, owner line | "… approves changes and merges …" | "… approves changes, performs commits and pushes …" |

Both files also refer to the owner by handle; replacing it with "Project Owner"
is suggested for consistency with the lab documentation.
