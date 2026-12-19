# Development Workflow

How work moves from an issue to a commit on `main`. Decision record:
[ADR-0006](adr/0006-main-only-owner-operated-git.md).

## Roles

| Role | Does | Does not |
|---|---|---|
| Project Owner | Approves scope and decisions; creates issues; performs every Git and GitHub write; runs Insomnia and runtime validation | — |
| ChatGPT | Architecture, research, planning, technical review; drafts GitHub issues | Create issues or write to repositories |
| Claude Code (MASTER-01 and workers) | Implementation, tests, documentation, mock integration runs, read-only Git inspection, suggested commit messages | Stage, commit, push, pull, merge, branch, create issues or PRs, edit `.env` |
| Local AI agents | Auxiliary coding, tests, documentation, log analysis through AI Core tasks | Write to repositories directly |

## Cycle

1. **Issue.** The owner creates or selects the GitHub issue. Drafts live in
   [issue-drafts.md](../planning/issue-drafts.md) until the owner creates them;
   issue numbers are never invented.
2. **Plan.** Read the issue, existing code and documentation; propose a plan and
   list decisions that need the owner.
3. **Implement on `main`** in the working tree. Preserve unrelated and
   uncommitted owner work.
4. **Verify.** In the repository's own virtual environment:
   `python -m ruff check .`, `python -m ruff format --check .`,
   `python -m pytest`. Mock integration runs use temporary isolated loopback
   ports and are cleaned up afterwards.
5. **Checkpoint.** Report files changed, test results, what is verified and what
   is not, and a suggested Conventional Commit message per repository.
6. **Owner review and commit.** The owner reviews the diff, validates (for
   example with Insomnia), commits and pushes. CI runs on `main`.
7. **Next phase** starts in a repository only after its previous checkpoint is
   committed.

## Rollback

Every checkpoint is one owner commit per repository. Rollback is `git revert`
of that commit by the owner. Configuration changes are listed in each checkpoint
so the owner can update the local `.env` (for example after the AI Core 0.2.0
migration: new required `API_*`, `ROUTER_*` and `ROBOT_*` variables).

## Standards

- English for code and documentation; explanations to the owner in Spanish.
- Python 3.12, type hints, pytest, Ruff. No comments or docstrings in Python
  code and tests; no comments in `pyproject.toml`, `.env.example` or workflow
  YAML.
- Configuration from `.env` only; no hidden defaults for required values.
- Each repository keeps its own virtual environment and installs only its own
  dependencies. New dependencies require owner approval first.
- No AI attribution in commits, issues, pull requests or public documentation.
- Status vocabulary: Implemented / Demonstrated / Proposed / Unverified /
  Deferred; "Implemented, owner validation pending" when automated tests pass
  but the owner has not validated.

## Branches

Only `main` is used. Remote branches `Dev` and `Test` in `jamswift-lab` and the
`feature/normalize-claude-filename` branches in `jamswift-robot-bridge` and
`jamswift-robotics` are owner-controlled; assistants do not modify them. A
`main → test → dev` flow may be introduced later by the owner and would need a
new ADR.
