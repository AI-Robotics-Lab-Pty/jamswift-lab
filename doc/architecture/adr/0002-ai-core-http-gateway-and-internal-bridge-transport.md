# ADR-0002: AI Core as HTTP Gateway; Robot Bridge on Internal TCP/JSON

- Status: Accepted (Bridge transport details proposed)
- Date: 2026-12-17
- Deciders: Project Owner (JamSwiftDev)
- Tracking: `jamswift-lab` issue #1 (LAB-01)

## Context

Several clients (manual testing with Insomnia now; local agents, MCP and
monitoring later) need access to inference and robotics capabilities. Exposing
llama.cpp, the Robot Bridge and ROS 2 to each client separately would multiply
entry points, duplicate validation and make security review harder.

## Decision

1. **AI Core is the single HTTP gateway** for lab clients, at
   `127.0.0.1:8000`. Clients do not call llama.cpp, the Robot Bridge or ROS 2
   directly.
2. **AI Core is the only consumer of llama.cpp** at `127.0.0.1:8080/v1`.
3. **The Robot Bridge exposes an internal TCP service with JSON messages**,
   consumed only by AI Core. The address `127.0.0.1:8765` is **proposed and
   unverified**.
4. **The Robot Bridge is the mandatory validation point** for robotic commands.
   AI Core may pre-validate, but the Bridge decides.

## Bridge protocol requirements (proposed)

The Bridge repository owns the canonical schema
([ADR-0003](0003-interface-ownership-and-compatibility-governance.md)). The
architecture requires the protocol to provide:

- Message framing defined by the Bridge (for example, newline-delimited JSON or
  length-prefixed frames).
- A protocol version in every message.
- A request identifier for correlating responses.
- Explicit accept/reject responses with a reason on rejection.
- Allow-listed command types with bounded parameters and a timeout.
- A safe-stop command and automatic safe stop on timeout or disconnect.

Illustrative, non-normative example of a request envelope:

```json
{
  "protocol_version": "0.1.0",
  "request_id": "2f6c1d0e-8a51-4c1e-9d0b-3b7e6f2a9c41",
  "type": "command",
  "command": "set_velocity",
  "params": {
    "linear_mps": 0.05,
    "angular_radps": 0.0
  },
  "timeout_ms": 1000
}
```

Field names and command names in this example are placeholders until the
Bridge publishes its schema in BR-01.

## Consequences

- Positive: one loopback-only entry point; consistent logging and
  validation; clients are decoupled from inference and robotics internals.
- Positive: TCP/JSON keeps the Bridge independent of HTTP frameworks and easy
  to test with plain sockets.
- Negative: AI Core becomes a central dependency; if it is down, no client can
  reach robotics. Acceptable for a single-operator lab.
- Negative: a custom TCP protocol needs its own framing, versioning and error
  model, specified and tested by the Bridge.
- The TCP link crosses the Windows/WSL2 boundary (see
  [ADR-0001](0001-hybrid-windows-wsl2-runtime-placement.md)).

## Alternatives considered

- HTTP for the Bridge: simpler tooling but adds a second HTTP stack and invites
  clients to bypass AI Core. Not chosen.
- Clients calling ROS 2 directly (for example via rosbridge): bypasses command
  validation. Rejected.

## Open questions

- Message framing choice and maximum message size.
- Whether AI Core ↔ Bridge needs a shared local secret in addition to loopback
  binding.
- Whether the Bridge streams state (push) or only answers requests (pull).

## Amendments (2026-12-17)

- The illustrative `set_velocity` message above is superseded by Robot Bridge
  protocol v0.1 ([ADR-0005](0005-robot-bridge-protocol-v0-1.md); canonical text
  in `jamswift-robot-bridge/docs/protocol.md`). The decisions of this ADR are
  unchanged.
- Open questions answered by v0.1: framing is a 4-byte big-endian length prefix
  with a 65536-byte maximum; telemetry is pull-only. The shared local secret
  between AI Core and the Bridge remains open.
