# Compatibility Matrix

Which component versions are known to work together, and how that is known.
Policy: ADR-0003 (owner publishes, consumer pins) and ADR-0007 (consumer-side
mirror and contract tests).

Last updated: 2026-12-17. All local work below is uncommitted until the Project
Owner creates the checkpoint commits.

## Component versions

| Component | Version | Repository HEAD before this work | State |
|---|---|---|---|
| `jamswift-ai-core` | 0.2.0 | `aa20b4b` (0.1.0 on CI) | Local changes, uncommitted |
| `jamswift-robot-bridge` | 0.1.0 | `731994b` | Local changes, uncommitted |
| `jamswift-robotics` | 0.1.0 (documentation and evidence tooling) | `aa51f83` | Local changes, uncommitted |
| `jamswift-lab` | documentation only | `01cbad2` | `doc/` untracked |

## Pairings

| Consumer | Provider | Interface version | Evidence | Status |
|---|---|---|---|---|
| AI Core 0.2.0 | Robot Bridge 0.1.0 | Bridge protocol `0.1` | Contract tests over the 13 golden examples copied into `tests/contract/bridge_v0_1/`; mock end-to-end run on temporary loopback ports | Implemented (mock), owner validation pending |
| AI Core 0.2.0 | llama.cpp router mode (owner installation) | OpenAI-compatible `/v1` | Unit tests with fakes; live behavior shown by owner only for AI-01 (0.1.0) | 0.1.0 Demonstrated; 0.2.0 Unverified against live server |
| AI Core 0.2.0 | llama.cpp `GET /slots` | — | Not called | Unverified (ADR-0004) |
| Robot Bridge 0.1.0 | Mock adapter (in-repo) | internal adapter interface | Bridge test suite (199 passed, Windows) | Implemented |
| Robot Bridge 0.1.0 | ROS 2 adapter / `jamswift-robotics` | ROS 2 topics (draft) | — | Proposed, not implemented |
| `jamswift-robotics` | ROS 2 Jazzy, Webots, e-puck driver | — | Owner reports earlier communication; no recorded evidence file yet | Unverified |

## Platforms

| Component | Windows 11, Python 3.12 | Ubuntu (CI), Python 3.12 | WSL2 Ubuntu 24.04 |
|---|---|---|---|
| AI Core 0.1.0 | CI passed (run on `aa20b4b`) | CI passed | Not targeted |
| AI Core 0.2.0 | Local: 583 passed, 4 skipped | Not yet run | Not targeted |
| Robot Bridge 0.1.0 | Local: 199 passed | Not yet run (CI proposed) | Proposed deployment target (ADR-0001), unverified |
| Robotics 0.1.0 | Local: 68 passed | Not yet run | Runtime target; ROS 2 Python strategy pending (D7) |

## Upgrade rules

1. A Bridge protocol change that is not backward compatible bumps the protocol
   version (`0.1` → `0.2`). The Bridge answers unknown versions with
   `UNSUPPORTED_VERSION`.
2. AI Core adds a new contract fixture directory for the new version before it
   switches; the old fixtures stay until the old version is dropped.
3. This matrix is updated in the same checkpoint as the change.
