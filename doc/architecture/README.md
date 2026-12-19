# Architecture Documentation

Project: JamSwiftDev AI & Robotics Lab
Tracking: `jamswift-lab` issue #1 (LAB-01), Phase 1; LAB-03 (issue #3) for CI
Status: Proposed for Project Owner review (updated 2026-12-17, MASTER-01 Phase 1)

This directory is the architecture baseline for the four-repository lab. The
`jamswift-lab` repository owns architecture governance, interface ownership
rules and compatibility policies. It does not own runtime code or canonical
interface schemas.

## Documents

| Document | Purpose |
| --- | --- |
| [Project status register](project-status.md) | Status of every capability, with evidence or the lack of it. |
| [System context](system-context.md) | Hosts, runtimes, network endpoints and trust boundaries. |
| [Component responsibilities](component-responsibilities.md) | What each component does and must not do. |
| [Repository boundaries](repository-boundaries.md) | Repository ownership, dependency direction and interface registry. |
| [Interfaces](interfaces.md) | HTTP and TCP contract summary, ID propagation, errors, limits, logging policy. |
| [Compatibility matrix](compatibility-matrix.md) | Component versions known to work together, with evidence. |
| [Sequence diagrams](sequence-diagrams.md) | Task, chat, timeout, robot command, stop and disconnect flows. |
| [Security and resources](security-and-resources.md) | Threat model, secrets handling and resource budget. |
| [Development workflow](development-workflow.md) | Main-only, owner-operated Git cycle and checkpoints. |
| [GitHub Actions strategy](github-actions-strategy.md) | CI baseline per repository (LAB-03). |
| [Manual validation procedures](../validation/manual-validation-procedures.md) | Cross-repository owner checklist. |
| [Issue drafts](../planning/issue-drafts.md) | Proposed issues for the owner to create. |
| [Instruction file corrections](../planning/claude-md-corrections.md) | Applied and proposed D1 corrections. |

## Architecture Decision Records

| ADR | Title | Status |
| --- | --- | --- |
| [ADR-0001](adr/0001-hybrid-windows-wsl2-runtime-placement.md) | Hybrid Windows 11 / WSL2 runtime placement | Accepted |
| [ADR-0002](adr/0002-ai-core-http-gateway-and-internal-bridge-transport.md) | AI Core as HTTP gateway; Robot Bridge on internal TCP/JSON | Accepted (Bridge transport details proposed) |
| [ADR-0003](adr/0003-interface-ownership-and-compatibility-governance.md) | Interface ownership and compatibility governance | Accepted |
| [ADR-0004](adr/0004-shared-inference-admission-and-bounded-http.md) | Shared inference admission and bounded concurrent HTTP | Accepted |
| [ADR-0005](adr/0005-robot-bridge-protocol-v0-1.md) | Robot Bridge protocol v0.1 | Accepted |
| [ADR-0006](adr/0006-main-only-owner-operated-git.md) | Main-only development with owner-operated Git | Accepted |
| [ADR-0007](adr/0007-consumer-side-protocol-mirror.md) | Consumer-side protocol mirror in AI Core | Accepted |

New ADRs use the next free number and the structure of the existing records:
context, decision, status of evidence, consequences and open questions.

## Capability status vocabulary

All documents in this directory use these labels. A capability has exactly one
label at a time.

| Label | Meaning |
| --- | --- |
| **Implemented** | Code exists in the owning repository and has recorded verification evidence (test run, CI run or manual procedure result). Written as **Implemented, owner validation pending** when automated tests pass but the owner has not yet validated it manually. |
| **Demonstrated** | Shown to work at some point, but the current runtime baseline has not been re-verified. |
| **Proposed** | Design decision recorded; no implementation exists yet. |
| **Unverified** | A configuration value or assumption that has not been tested in this environment. |
| **Deferred** | Deliberately out of scope for the current milestone. |

## Fixed constraints

- All robotics is virtual. No physical robot may be connected or commanded.
- Local-first: local inference is the default; cloud use requires owner approval.
- Hardware: AMD Radeon RX 9070 XT (16 GB VRAM), 32 GB RAM, Vulkan backend.
- One inference model loaded at a time; inference context of 16384 tokens.
- All services bind to loopback (`127.0.0.1`) and are not exposed to the LAN
  or the internet.

## Related material

- `CLAUDE.md` at the repository root: project mission and team responsibilities.
- `doc/LOCAL_FIRST_WORKFLOW.md`: local-first workflow draft tracked by LAB-02.
  It is a separate draft and is not part of this document set. Its branch and
  pull request steps predate decision D1; corrections are proposed in
  [claude-md-corrections.md](../planning/claude-md-corrections.md).
