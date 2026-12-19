# Project Status Register

Status vocabulary: see [the architecture index](README.md#capability-status-vocabulary).

Evidence in this register was supplied by the Project Owner and the planning
session. It was not re-verified by inspecting sibling repositories during LAB-01.
The MASTER-01 update (2026-12-17) is based on local test runs and a mock
end-to-end reference run on uncommitted work; owner validation is pending.
Update an entry only with new evidence (commit, CI run, test output or a
recorded manual procedure).

Last updated: 2026-12-17 (MASTER-01 Phase 1).

## Work items

| ID | Repository | Description | Status | Evidence |
| --- | --- | --- | --- | --- |
| LAB-01 | `jamswift-lab` | Document system architecture (issue #1) | Phase 1 in review | This document set |
| LAB-02 | `jamswift-lab` | Local-first workflow (issue #2) | Draft, not committed | `doc/LOCAL_FIRST_WORKFLOW.md` (untracked) |
| LAB-03 | `jamswift-lab` | GitHub Actions strategy (issue #3) | Draft | [github-actions-strategy.md](github-actions-strategy.md) |
| AI-01 | `jamswift-ai-core` | Local inference client (issue number to confirm: #1 per `docs/inference-client.md`, #2 per the earlier register) | Completed | HEAD `aa20b4b`; CI run `50012586541` succeeded (Ubuntu and Windows: 286 passed, 4 skipped) |
| AI-02 | `jamswift-ai-core` | Task routing, shared admission, bounded HTTP (0.2.0) | Implemented, owner validation pending; issue not yet created | Local Windows run: 583 passed, 4 skipped; Ruff clean; uncommitted; not yet on CI |
| AI-03 (proposed) | `jamswift-ai-core` | Robot gateway, mock integration | Implemented, owner validation pending; issue not yet created | Included in the run above; mock end-to-end run |
| BR-01 | `jamswift-robot-bridge` | Robot Bridge foundation (issue #1) | Implemented, owner validation pending | Local Windows run: 199 passed; Ruff clean; uncommitted |
| BR-02 | `jamswift-robot-bridge` | Protocol v0.1 (issue #3) | Implemented, owner validation pending | `docs/protocol.md`, 13 golden examples |
| BR-04 | `jamswift-robot-bridge` | TCP server, validation, timeouts (issue #5) | Implemented with mock adapter, owner validation pending | Same run |
| BR-05 | `jamswift-robot-bridge` | ROS 2 adapter (issue #6) | Proposed | Blocked on runtime evidence and owner authorization |
| RB-docs | `jamswift-robotics` | Runtime verification docs and evidence tooling | Implemented (documentation and tooling), runtime facts Unverified | Local Windows run: 68 passed; Ruff clean; uncommitted |

## Capabilities

| Capability | Owner | Status | Notes |
| --- | --- | --- | --- |
| llama.cpp server with Vulkan on Windows, `127.0.0.1:8080/v1` | Local runtime (operator-managed) | Implemented | Used by AI-01. Model files are not tracked in any repository. |
| AI Core local inference client | `jamswift-ai-core` | Implemented | AI-01; see evidence above. |
| AI Core HTTP gateway, loopback (example port 8000) | `jamswift-ai-core` | Implemented, owner validation pending | Bounded concurrency and S1 header checks; see [interfaces.md](interfaces.md). The earlier register listed it as Proposed. |
| AI task routing and shared inference admission (AI-02) | `jamswift-ai-core` | Implemented, owner validation pending | [ADR-0004](adr/0004-shared-inference-admission-and-bounded-http.md). Not validated against the live llama.cpp server. |
| AI Core robot gateway (mock) | `jamswift-ai-core` | Implemented, owner validation pending | Commands disabled by default; token required when enabled. |
| Robot Bridge TCP/JSON service v0.1 | `jamswift-robot-bridge` | Implemented with mock adapter, owner validation pending | Runs on Windows loopback for the MVP (D8, example port 8765). WSL2 placement Proposed/Unverified. |
| Robot command validation and safe-stop | `jamswift-robot-bridge` | Implemented with mock adapter, owner validation pending | Busy rejection, stop preemption, watchdog, stop on disconnect. Not verified with ROS 2 or Webots. |
| AI Core → Bridge mock end-to-end | Both | Implemented, owner validation pending | Assistant-run on temporary isolated loopback ports; see [manual validation](../validation/manual-validation-procedures.md). |
| Bridge → ROS 2 → Webots motion | `jamswift-robot-bridge`, `jamswift-robotics` | Proposed | No ROS 2 adapter; movement not authorized yet. |
| CI on Ubuntu and Windows | Each code repository | Implemented for `jamswift-ai-core` 0.1.0; workflows prepared locally for Bridge and Robotics | See [github-actions-strategy.md](github-actions-strategy.md). |
| ROS 2 Jazzy on WSL2 Ubuntu 24.04 | `jamswift-robotics` | Demonstrated | Current runtime baseline pending verification. |
| Webots R2027a on Windows 11 | `jamswift-robotics` | Demonstrated | Controller compatibility with ROS 2 Jazzy requires review. |
| ROS 2 ↔ Webots communication (e-puck) | `jamswift-robotics` | Demonstrated | Previously tested; not re-verified on the current baseline. |
| WSL2 networking mode (NAT or mirrored) | Operator | Unverified | Determines cross-boundary loopback reachability. See [ADR-0001](adr/0001-hybrid-windows-wsl2-runtime-placement.md). |
| Insomnia manual HTTP testing | Operator; collections in `jamswift-ai-core` | Proposed | Procedures documented; owner validation pending. Only sanitized collections may be committed. |
| MCP adapter for local agents | `jamswift-ai-core` (expected) | Deferred | Not implemented. |
| Specialized local agents | `jamswift-ai-core` (expected) | Deferred | Not implemented. |
| Physical robots | None | Deferred | Out of scope. Robotics remains virtual. |
| Real-time monitoring dashboard | Unassigned | Deferred | Mentioned in the project description; no design yet. |

## Verification backlog

These checks are required before the related capabilities can move to
**Implemented**. Their procedures belong in `jamswift-lab` (see
[repository boundaries](repository-boundaries.md#documentation-ownership)).

1. Record the WSL2 networking mode and test loopback reachability in both
   directions (Windows → WSL2 and WSL2 → Windows).
2. Re-verify the ROS 2 Jazzy + Webots R2027a e-puck baseline and record the
   exact `webots_ros2` package version used.
3. Confirm the llama.cpp endpoint and loaded model through `GET /v1/models`.
4. Confirm that no service listens on a non-loopback interface.
5. Owner validation of AI Core 0.2.0 and Robot Bridge 0.1.0 with Insomnia
   ([procedures](../validation/manual-validation-procedures.md), V1-V3).
6. Check whether llama.cpp `GET /slots` is enabled in router mode (ADR-0004).
7. First CI runs of AI Core 0.2.0, Robot Bridge and Robotics on Ubuntu and Windows.
8. Decide the WSL Python strategy for `rclpy` (decision D7).
