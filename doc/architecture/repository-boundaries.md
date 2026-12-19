# Repository Boundaries

Status vocabulary: see [the architecture index](README.md#capability-status-vocabulary).

GitHub organization: `AI-Robotics-Lab-Pty`.

## Repositories

| Repository | Owns | Does not own |
| --- | --- | --- |
| `jamswift-lab` | Architecture governance, ADRs, interface ownership and compatibility policies, project status register, cross-repository manual validation procedures | Runtime code, canonical schemas, Insomnia collections |
| `jamswift-ai-core` | AI Core service, llama.cpp client, routing, future agents and MCP adapter, HTTP API schema, sanitized Insomnia collections | ROS 2 packages, Bridge protocol schema |
| `jamswift-robot-bridge` | Bridge service, TCP/JSON protocol and its canonical schemas, command validation and safe-stop | AI inference, ROS 2 interface definitions |
| `jamswift-robotics` | ROS 2 packages, ROS 2 interface definitions, Webots worlds and controllers, launch files | AI logic, Bridge protocol |

## Dependency direction

Runtime and build dependencies flow in one direction. A repository may consume
another repository's published interface but must not import its internal
code.

```mermaid
flowchart LR
    lab["jamswift-lab<br/>(governance)"]
    ai["jamswift-ai-core"]
    br["jamswift-robot-bridge"]
    rb["jamswift-robotics"]

    ai -->|"consumes Bridge protocol"| br
    br -->|"consumes ROS 2 interfaces"| rb

    lab -. "policy only" .-> ai
    lab -. "policy only" .-> br
    lab -. "policy only" .-> rb
```

Rules:

- `jamswift-ai-core` → `jamswift-robot-bridge` → `jamswift-robotics`. No
  reverse runtime dependency is allowed.
- `jamswift-lab` has no runtime dependency on any repository and no repository
  has a runtime dependency on it. Its links are governance only.
- Consumers pin the interface version they use (see
  [ADR-0003](adr/0003-interface-ownership-and-compatibility-governance.md)).
- No shared code library exists between repositories. Introducing one requires
  a new ADR. AI Core keeps a consumer-side protocol mirror and copies of the
  Bridge golden examples as contract fixtures
  ([ADR-0007](adr/0007-consumer-side-protocol-mirror.md)).
- Contract summaries, versions and evidence: [interfaces.md](interfaces.md) and
  [compatibility-matrix.md](compatibility-matrix.md).

## Interface registry

Each interface has exactly one provider, which owns its canonical schema.

| Interface | Provider (schema owner) | Consumers | Transport | Status |
| --- | --- | --- | --- | --- |
| AI Core HTTP API (`/api/v1`, incl. robot endpoints) | `jamswift-ai-core` | Insomnia, future agents and monitoring | HTTP, loopback, port from `.env` (example 8000) | Implemented, owner validation pending |
| llama.cpp OpenAI-compatible API | llama.cpp upstream | `jamswift-ai-core` only | HTTP `127.0.0.1:8080/v1` | Implemented |
| Robot Bridge protocol v0.1 | `jamswift-robot-bridge` | `jamswift-ai-core` | Length-prefixed TCP/JSON, loopback, port from `.env` (example 8765) | Implemented with mock adapter, owner validation pending; WSL2 placement unverified |
| ROS 2 robot interfaces | `jamswift-robotics` | `jamswift-robot-bridge` (future ROS 2 adapter, BR-05) | ROS 2 topics, services, actions | Demonstrated (e-puck); Bridge adapter Proposed |
| Webots controller link | `jamswift-robotics` (via `webots_ros2`) | ROS 2 graph | `webots_ros2` | Demonstrated |

## Documentation ownership

| Artifact | Location |
| --- | --- |
| Architecture, ADRs, status register | `jamswift-lab/doc/architecture/` |
| Cross-repository manual validation procedures | `jamswift-lab/doc/validation/` |
| Canonical HTTP API schema and sanitized Insomnia collections | `jamswift-ai-core` |
| Canonical Bridge JSON schemas | `jamswift-robot-bridge` |
| ROS 2 interface definitions | `jamswift-robotics` |
| Component-specific usage and developer docs | The owning repository |

`jamswift-lab` may reference provider schemas by repository and version, but
must not copy them as normative content. Examples in this repository are
illustrative only.
