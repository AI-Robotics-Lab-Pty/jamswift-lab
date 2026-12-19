# ADR-0006: Main-Only Development with Owner-Operated Git

- Status: Accepted
- Date: 2026-12-17
- Deciders: Project Owner (decision D1)
- Tracking: `jamswift-lab` issues #1 (LAB-01) and #2 (LAB-02)

## Context

Earlier instructions in several repositories asked for feature branches, pull
requests and "never commit to main". `jamswift-ai-core` already works on `main`
by owner decision. Mixed rules caused conflicting guidance for assistants.

## Decision

1. `main` is the only authorized development branch in all four repositories.
   A `main → test → dev` flow may be introduced later by the Project Owner.
2. The Project Owner performs **all** Git and GitHub write operations: staging,
   commits, pushes, pulls, merges, branch creation or deletion, issues, pull
   requests, projects, releases and repository settings. Assistants may run
   read-only Git inspection and suggest commands.
3. Work is delivered in **checkpoints**, one per phase and repository. The owner
   commits each checkpoint before the next phase starts in that repository, so
   every commit on `main` is a rollback point (`git revert <sha>` by the owner).
4. Commit messages follow Conventional Commits and Semantic Versioning, reference
   real issue numbers only when verified, and contain no AI attribution.
5. Existing branches (`origin/Dev`, `origin/Test` in `jamswift-lab`;
   `feature/normalize-claude-filename` in `jamswift-robot-bridge` and
   `jamswift-robotics`) remain under owner control. Assistants do not edit the
   lowercase `claude.md` files in those repositories until the owner resolves
   the normalization branches.
6. An authorized master session (MASTER-01) may coordinate the four repositories
   from the parent workspace. Each repository stays independently installable
   and testable, with its own Python environment.

## Consequences

- Positive: one consistent rule; owner keeps full control of history.
- Negative: no PR-based review trail; review happens on checkpoint diffs before
  the owner commits.
- Superseded guidance: the feature-branch and PR lines in `jamswift-lab/CLAUDE.md`
  (corrected), the Bridge and Robotics `claude.md` files and
  `doc/LOCAL_FIRST_WORKFLOW.md` (corrections proposed in
  [claude-md-corrections.md](../../planning/claude-md-corrections.md)).
