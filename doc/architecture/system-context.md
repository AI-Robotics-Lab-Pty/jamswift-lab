# System Context

Status vocabulary: see [the architecture index](README.md#capability-status-vocabulary).

## Overview

The lab runs on a single Windows 11 workstation. Windows hosts the GPU-bound
and GUI-bound workloads (inference, AI Core, Webots, Insomnia). WSL2 Ubuntu
24.04 hosts the ROS 2 Jazzy graph and, as a proposal, the Robot Bridge. The
placement rationale is recorded in
[ADR-0001](adr/0001-hybrid-windows-wsl2-runtime-placement.md). For the MVP the
Robot Bridge runs with its mock adapter on Windows loopback (decision D8); the
diagram below shows the target placement. Ports are configured in each
repository's `.env`; the values shown are the `.env.example` defaults.

```mermaid
flowchart LR
    operator([Project Owner / operator])
    agents([External assistants<br/>ChatGPT, Claude Code])

    subgraph WIN["Windows 11 host"]
        insomnia[Insomnia<br/>manual HTTP testing]
        aicore["AI Core<br/>HTTP 127.0.0.1:8000<br/>(implemented, owner validation pending)"]
        llama["llama.cpp + Vulkan<br/>127.0.0.1:8080/v1<br/>(implemented)"]
        webots["Webots R2027a<br/>(demonstrated)"]
    end

    subgraph WSL["WSL2 Ubuntu 24.04"]
        bridge["Robot Bridge<br/>TCP/JSON 127.0.0.1:8765<br/>(WSL2 placement proposed;<br/>MVP mock runs on Windows)"]
        ros["ROS 2 Jazzy graph<br/>(demonstrated)"]
    end

    operator --> insomnia
    insomnia -->|HTTP| aicore
    agents -. "development only,<br/>no runtime access" .-> operator
    aicore -->|"HTTP, OpenAI-compatible"| llama
    aicore -->|"TCP/JSON v0.1 (implemented, mock)"| bridge
    bridge -->|"ROS 2 topics/services (proposed)"| ros
    ros <-->|"webots_ros2 controller<br/>(demonstrated)"| webots
```

External assistants (ChatGPT, Claude Code) are development-time participants.
They have no runtime connection to any lab service.

## Endpoints

| Endpoint | Host | Protocol | Owner | Status |
| --- | --- | --- | --- | --- |
| `127.0.0.1:8000` | Windows | HTTP | `jamswift-ai-core` | Implemented, owner validation pending |
| `127.0.0.1:8080/v1` | Windows | HTTP, OpenAI-compatible | llama.cpp (consumed by `jamswift-ai-core`) | Implemented |
| `127.0.0.1:8765` | Windows (MVP, mock adapter); WSL2 proposed | Length-prefixed TCP/JSON, protocol v0.1 | `jamswift-robot-bridge` | Implemented with mock adapter on Windows, owner validation pending; WSL2 unverified |
| ROS 2 DDS | WSL2 | ROS 2 middleware | `jamswift-robotics` | Demonstrated |
| Webots controller link | Windows ↔ WSL2 | `webots_ros2` | `jamswift-robotics` | Demonstrated; version compatibility under review |

## Trust and security boundaries

```mermaid
flowchart TB
    subgraph B0["Boundary 0: outside the workstation"]
        net[LAN / internet]
        cloud[Cloud AI services]
    end
    subgraph B1["Boundary 1: loopback-only services"]
        aicore[AI Core]
        llama[llama.cpp]
        bridge[Robot Bridge]
    end
    subgraph B2["Boundary 2: virtual actuation"]
        ros[ROS 2]
        webots[Webots]
    end
    net -.->|"blocked: no inbound exposure"| aicore
    aicore -.->|"no automatic cloud fallback;<br/>owner approval required"| cloud
    aicore -->|"untrusted model output"| bridge
    bridge -->|"validated, bounded commands only"| ros
    ros --> webots
```

| Boundary | Rule |
| --- | --- |
| Network exposure | Every service binds to `127.0.0.1`. No port forwarding, no `0.0.0.0` binding, no LAN access. |
| Cloud | No automatic cloud fallback. Paid APIs and new services require owner approval. |
| Model output | LLM output is untrusted data. It is parsed and validated before any use. |
| Actuation | The Robot Bridge is the single validation point before ROS 2. Commands are bounded, time-limited and must support a safe stop. |
| Virtual only | No physical robot driver, serial port or hardware interface may be connected. |
| Secrets | No credentials, API keys or tokens in repositories, Insomnia collections, logs or prompts. |
| Privilege | Services run as unprivileged users. No `sudo` for normal operation. |

## Resource constraints

- One inference model loaded at a time (16 GB VRAM).
- Inference context: 16384 tokens. AI Core must budget prompts and outputs
  against this limit and treat truncated output as incomplete.
- Webots rendering and llama.cpp share the same GPU. Running a large model
  while Webots renders may degrade both; this contention is unmeasured.
- 32 GB RAM is shared between Windows, WSL2 (configurable limit), Webots and
  model offload.

## Integration risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| WSL2 networking mode unknown. In NAT mode, WSL2 cannot reach Windows services through `127.0.0.1`; in mirrored mode it can. | Bridge placement and AI Core ↔ Bridge reachability may fail. | Verify the mode first; keep the Bridge port configurable; revisit [ADR-0001](adr/0001-hybrid-windows-wsl2-runtime-placement.md) if needed. |
| Webots R2027a and ROS 2 Jazzy `webots_ros2` compatibility not confirmed. | Simulation baseline may break. | Re-verify the e-puck baseline and pin versions. |
| GPU contention between Webots and llama.cpp. | Latency spikes, VRAM exhaustion. | Measure; prefer smaller models while simulating. |
| Bridge protocol drift. | AI Core and Bridge may diverge. | Protocol v0.1 specified by the Bridge ([ADR-0005](adr/0005-robot-bridge-protocol-v0-1.md)); AI Core pins it with contract tests over the golden examples ([ADR-0007](adr/0007-consumer-side-protocol-mirror.md)). |
| Unvalidated AI-generated commands. | Unsafe or unbounded simulated actions. | Validation and safe-stop in the Bridge are mandatory before ROS 2 integration. Implemented with the mock adapter; AI-generated commands are not connected. |
| Ambiguous inference timeout. | Overlapping GPU work if a new request starts while llama.cpp still generates. | Admission enters `recovering` until the owner restarts AI Core ([ADR-0004](adr/0004-shared-inference-admission-and-bounded-http.md)). |

Security posture and resource budget: [security-and-resources.md](security-and-resources.md).
