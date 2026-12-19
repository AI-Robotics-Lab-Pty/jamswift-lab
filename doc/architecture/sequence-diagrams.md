# Sequence Diagrams

Behavior of AI Core 0.2.0 and Robot Bridge 0.1.0 as implemented (mock adapter).
Canonical behavior is defined in each repository's documentation; see
[interfaces.md](interfaces.md).

## Component view

```mermaid
flowchart LR
    Client["Insomnia / local client"] -->|HTTP loopback| API
    subgraph AICore["AI Core (Windows)"]
        API["Bounded HTTP server<br/>S1 header checks"]
        Adm["InferenceAdmission<br/>idle / busy / recovering"]
        Router["Task router<br/>FIFO + single worker"]
        Gateway["Robot gateway<br/>token, limits, deadline"]
        API --> Router
        API --> Adm
        Router --> Adm
        API --> Gateway
    end
    Adm -->|HTTP| LLM["llama.cpp server<br/>(one model)"]
    Gateway -->|"TCP control connection"| Bridge
    Gateway -.->|"TCP stop connection"| Bridge
    subgraph BridgeBox["Robot Bridge (Windows loopback, MVP)"]
        Bridge["Server + dispatcher"] --> Sup["Motion supervisor<br/>+ watchdog"]
        Sup --> Mock["Mock adapter"]
    end
    Sup -.->|Proposed| ROS["ROS 2 adapter → Webots e-puck"]
```

## Task submit and execute

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AI Core API
    participant R as Router worker
    participant Ad as Admission
    participant L as llama.cpp
    C->>A: POST /api/v1/tasks (X-Correlation-ID)
    A->>A: validate type, input size
    A->>R: enqueue (correlation_id stored)
    A-->>C: 202 {task_id, status: queued} + Location
    R->>Ad: try_acquire (worker waits for a release if refused)
    Ad-->>R: busy (holder = task)
    R->>L: chat completion (route model, max_tokens)
    L-->>R: completion
    R->>Ad: release → idle
    R->>R: succeeded, or needs_human (reason)
    C->>A: GET /api/v1/tasks/{task_id}
    A-->>C: 200 {status, result}
```

## Chat while inference is busy (409)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AI Core API
    participant Ad as Admission
    Note over Ad: busy (task running) or tasks queued
    C->>A: POST /api/v1/chat
    A->>Ad: try_acquire (non-blocking)
    Ad-->>A: refused
    A-->>C: 409 INFERENCE_BUSY
    C->>A: GET /health (priority slot)
    A-->>C: 200 {admission: busy}
```

## Upstream timeout → recovering

```mermaid
sequenceDiagram
    participant R as Router worker
    participant Ad as Admission
    participant L as llama.cpp
    participant C as Client
    participant O as Project Owner
    R->>L: chat completion
    Note over L: still generating
    R--xL: client timeout (ROUTER_TASK_TIMEOUT_S)
    R->>Ad: mark recovering
    R->>R: task → timed_out
    C->>R: POST /api/v1/tasks
    R-->>C: 409 INFERENCE_RECOVERING
    Note over R: queued tasks wait and expire normally
    O->>L: confirm idle or restart llama.cpp
    O->>R: restart AI Core
    Note over Ad: new process starts idle
```

## Robot command accepted → telemetry

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AI Core
    participant B as Robot Bridge
    participant S as Supervisor + mock
    C->>A: POST /api/v1/robot/commands (Bearer token)
    A->>A: enabled? token (constant-time)? limits? deadline?
    A->>B: command {request_id: aic-…, correlation_id, ttl_ms = remaining}
    B->>B: validate, dedup, TTL (monotonic)
    B->>S: start motion (owner = this connection)
    B-->>A: ok {state: executing}
    A-->>C: 202 (acceptance, not completion)
    C->>A: GET /api/v1/robot/telemetry
    A->>B: telemetry
    B-->>A: ok {motion_state, odometry, sequence, simulated: true}
    A-->>C: 200
    Note over S: duration elapsed → completed / duration_elapsed
```

## Stop path (never blocked by admission)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AI Core
    participant B as Robot Bridge
    Note over A: inference may be busy; general HTTP slots may be full
    C->>A: POST /api/v1/robot/stop (priority slot, no token)
    A->>B: new TCP connection, stop (stop-only slot if general slots full)
    B->>B: stop motion now (exempt from dedup and busy)
    B-->>A: ok {state: stopped, reason: stop_command}
    A-->>C: 200
```

## Owner disconnect → safe stop

```mermaid
sequenceDiagram
    participant A as AI Core
    participant B as Robot Bridge
    participant S as Supervisor
    A->>B: command (control connection)
    B->>S: motion owned by connection
    Note over A: process killed, or command timed out
    A--xB: control connection closed
    B->>S: stop(client_disconnected)
    Note over S: last_command = stopped / client_disconnected
    Note over A,B: on 504 ROBOT_BRIDGE_TIMEOUT AI Core also sends an explicit stop on a new connection
```

Owner-disconnect stop was observed in the mock end-to-end run (elapsed 16 ms on
the mock adapter). Behavior with ROS 2 and Webots is unverified.
