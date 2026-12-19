# GitHub Actions Strategy

- Status: Proposed for `jamswift-lab`; Implemented in `jamswift-ai-core`;
  prepared locally (uncommitted) for `jamswift-robot-bridge` and
  `jamswift-robotics`
- Tracking: `jamswift-lab` issue #3 (LAB-03)

## Goals

- Every push to `main` runs lint and unit tests on Windows and Ubuntu.
- CI never needs secrets, a GPU, llama.cpp, ROS 2 or Webots.
- Minimal permissions and pinned third-party actions.

## Baseline workflow (per code repository)

| Element | Choice |
|---|---|
| Triggers | `push` and `pull_request` on `main`, `workflow_dispatch` |
| Permissions | `contents: read` only |
| Concurrency | `ci-${{ github.ref }}`, cancel in progress |
| Matrix | `ubuntu-latest`, `windows-latest`; `fail-fast: false`; 15-minute timeout |
| Checkout | `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1` (v7.0.1), `persist-credentials: false` |
| Python | `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` (v7.1.0), Python 3.12, pip cache keyed on `pyproject.toml` |
| Steps | `pip install -e ".[dev]"`, `ruff check .`, `ruff format --check .`, `pytest` |

Actions are pinned to full commit SHAs; the version is noted in the step name.
Workflow YAML carries no comments (project standard).

## Per repository

| Repository | Workflow | Status | Notes |
|---|---|---|---|
| `jamswift-ai-core` | `.github/workflows/ci.yml` | Implemented; last verified run passed on `aa20b4b` (0.1.0: 286 passed, 4 skipped on each OS) | 0.2.0 not yet run on CI. Integration tests against llama.cpp are skipped unless `LLM_INTEGRATION=1`, which CI never sets. |
| `jamswift-robot-bridge` | `.github/workflows/ci.yml` | Prepared locally, uncommitted | Same baseline; test step named "Unit and loopback tests" because tests open loopback sockets. Ubuntu behavior unverified until first run. |
| `jamswift-robotics` | `.github/workflows/ci.yml` | Prepared locally, uncommitted | Same baseline. ROS 2 / Webots checks stay out of CI. |
| `jamswift-lab` | none | Proposed | Documentation only. Candidate later: Markdown link check. No workflow until the owner approves a tool. |

## Known CI considerations

- Loopback socket tests: on Windows a connection to a closed port can time out
  instead of being refused; tests must not depend on immediate refusal.
- Tests must not use the default pytest temp directory assumptions of one OS;
  use `tmp_path`.
- No job may contact the owner's llama.cpp server or start persistent services.

## Not in scope

- Release automation, publishing packages, Dependabot configuration and branch
  protection rules are owner decisions (repository configuration) and are not
  changed by assistants.
- Self-hosted runners (would expose the workstation) are rejected for now.
