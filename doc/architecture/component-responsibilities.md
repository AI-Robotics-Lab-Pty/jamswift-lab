# Component Responsibilities

Status vocabulary: see [the architecture index](README.md#capability-status-vocabulary).

Each component has one owner and a clear "must not" list. Repository ownership
is described in [repository boundaries](repository-boundaries.md).

## AI Core

- Repository: `jamswift-ai-core`
- Runtime: Windows 11, `127.0.0.1:8000` (HTTP)
- Status: inference client **Implemented** (AI-01); gateway, routing (AI-02)
  and mock robot gateway **Implemented, owner validation pending**; MCP and
  specialized agents **Deferred**

Responsibilities:

- Centralized HTTP gateway for all lab clients (Insomnia, future agents, future
  monitoring).
- Local inference client for llama.cpp (`127.0.0.1:8080/v1`), including model
  discovery through `GET /models`, token budgeting against the 16384-token
  context and detection of empty or truncated output.
- Task routing between local agents (AI-02).
- Forwarding validated, authenticated robot commands to the Robot Bridge
  (implemented with the mock adapter; AI-generated intents are not connected).
- Owning and publishing the canonical schema of its HTTP API, plus sanitized
  Insomnia collections for it.

Must not:

- Talk to ROS 2 or Webots directly. All robotics access goes through the
  Robot Bridge.
- Fall back to a cloud provider automatically.
- Load or switch models outside the one-model policy.
- Bind to a non-loopback interface.

## llama.cpp inference server

- Owner: operator-managed local runtime; consumed only by AI Core
- Runtime: Windows 11, Vulkan, `127.0.0.1:8080/v1`
- Status: **Implemented**

Responsibilities:

- Serve one loaded model through the OpenAI-compatible API.

Must not:

- Be called directly by Robot Bridge or robotics code.
- Be exposed beyond loopback.

Model files and server launch configuration are not tracked in any repository.

## Robot Bridge

- Repository: `jamswift-robot-bridge`
- Runtime: Windows loopback for the MVP with the mock adapter (decision D8);
  WSL2 Ubuntu 24.04 (**Proposed**). TCP port from `.env` (example 8765)
- Status: **Implemented with mock adapter, owner validation pending**
  (BR-01, BR-02, BR-04); ROS 2 adapter **Proposed** (BR-05)

Responsibilities:

- Internal TCP/JSON service between AI Core and ROS 2.
- Owning the canonical JSON message schemas and protocol version.
- Validating every command: schema, allow-listed command types, value ranges,
  rate limits and timeouts.
- Safe-stop behavior on invalid input, timeout or connection loss.
- Translating validated commands into ROS 2 interfaces published by
  `jamswift-robotics`, and returning state and acknowledgements.

Must not:

- Call llama.cpp or any AI model.
- Accept commands from any client other than the configured AI Core endpoint
  and local test tools.
- Connect to physical hardware.

## ROS 2 graph

- Repository: `jamswift-robotics`
- Runtime: WSL2 Ubuntu 24.04, ROS 2 Jazzy
- Status: **Demonstrated** (baseline pending verification)

Responsibilities:

- ROS 2 packages, launch files, robot descriptions and controllers for
  simulated robots (initially the e-puck).
- Owning the ROS 2 topic, service and action interfaces that the Bridge uses.

Must not:

- Depend on AI Core, llama.cpp or the Bridge protocol.

## Webots simulator

- Repository: worlds and controllers in `jamswift-robotics`
- Runtime: Windows 11, Webots R2027a
- Status: **Demonstrated**; controller compatibility under review

Responsibilities:

- Physics simulation and rendering of virtual robots and worlds.

## Insomnia

- Runtime: Windows 11, operator tool
- Status: **Proposed** as the manual HTTP test client

Responsibilities:

- Manual exploration and validation of AI Core HTTP endpoints.

Rules:

- Collections are committed only in the HTTP provider repository
  (`jamswift-ai-core`) and only after removing tokens, cookies, personal paths
  and environment secrets.

## jamswift-lab

- Status: **Implemented** as a documentation repository

Responsibilities:

- Architecture governance, ADRs, interface ownership rules and compatibility
  policies.
- Project status register and cross-repository coordination.
- Manual validation procedures that span more than one repository.

Must not:

- Contain runtime code or canonical interface schemas.

## Request flow (proposed)

The flow below is a target design. It is not implemented end-to-end: the AI
Core → Bridge part works with the mock adapter only. Implemented flows are in
[sequence-diagrams.md](sequence-diagrams.md).

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Insomnia)
    participant A as AI Core :8000
    participant L as llama.cpp :8080
    participant B as Robot Bridge :8765
    participant R as ROS 2
    participant W as Webots

    C->>A: HTTP request (task)
    A->>L: POST /v1/chat/completions
    L-->>A: completion (untrusted)
    A->>A: parse and pre-validate intent
    A->>B: JSON command (versioned envelope)
    B->>B: schema, allow-list, bounds, rate limit
    alt valid
        B->>R: ROS 2 message / service call
        R->>W: controller update
        W-->>R: simulated state
        R-->>B: state / result
        B-->>A: accepted + result
    else invalid or timeout
        B->>R: safe stop
        B-->>A: rejected + reason
    end
    A-->>C: HTTP response
```
