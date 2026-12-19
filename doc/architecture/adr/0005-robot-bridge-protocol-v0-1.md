# ADR-0005: Robot Bridge Protocol v0.1

- Status: Accepted (implemented with the mock adapter, owner validation pending)
- Date: 2026-12-17
- Deciders: Project Owner (decisions D2, D3, D8, D10)
- Tracking: `jamswift-robot-bridge` issues #1 (BR-01), #3 (BR-02), #5 (BR-04)

## Context

ADR-0002 made the Robot Bridge an internal TCP/JSON service consumed only by
AI Core and left framing, lifecycle and safety semantics open. This ADR records
the decisions. **The canonical specification is
`jamswift-robot-bridge/docs/protocol.md` and its golden examples in
`examples/messages/`.** This record is not normative.

## Decision

| Topic | Decision |
|---|---|
| Framing | 4-byte unsigned big-endian length prefix + UTF-8 JSON object; 1 ≤ length ≤ 65536. Length 0 or > 65536 closes the connection. |
| Envelope | Exact keys: `protocol` (`jamswift.robot-bridge`), `version` (`0.1`), `type`, `request_id`, `correlation_id`, `ttl_ms`, `payload`. Unknown keys rejected. IDs match `^[A-Za-z0-9._-]{1,64}$`. |
| Commands | `forward`/`backward` (`linear_speed_mps`), `left`/`right` (`angular_speed_radps`), each with `duration_ms`; `stop`, `status`, `telemetry`, `ping` with `{}` payload. NaN, Infinity, booleans as numbers and out-of-range values rejected. |
| Limits | Hard caps in code: 0.10 m/s, 1.0 rad/s, 3000 ms (provisional software limits, not validated against the Webots e-puck). Configuration may only lower them. |
| Responses | One response frame per request, in order; `ok` with `payload` or `error {code, message, details}`. No unsolicited frames in v0.1 (telemetry is pull-only). |
| Lifecycle states | `accepted`, `dispatched`, `executing`, `completed`, `stopped`, `failed`; `rejected` is an error response. Acceptance never means verified completion. |
| Concurrent motion | A motion request while motion is active → `ROBOT_BUSY`, no state change. |
| Stop | Always executed, preempts motion, exempt from deduplication and busy state. |
| Ownership | The connection that started the motion owns it. If it closes for any reason, the motion stops with `client_disconnected`. |
| Connections | `BRIDGE_MAX_CONNECTIONS` general slots plus one reserved stop-only slot; beyond that `SERVER_BUSY` and close. |
| Staleness | `ttl_ms` (1-10000) measured on the Bridge with a monotonic clock from frame receipt; undispatchable in time → `STALE_COMMAND`. No wall-clock validation (Windows and WSL2 clocks may differ). The sender enforces its own monotonic deadline. |
| Replay | Bounded FIFO memory of recent `request_id`s; duplicates (non-stop) → `DUPLICATE_REQUEST`, not executed. |
| Watchdog | Duration enforced by a supervisor tick plus an independent watchdog thread that forces `adapter.stop()` after deadline + grace. |
| Deployment (MVP) | Mock adapter on Windows loopback, address from `.env` (example `127.0.0.1:8765`). WSL2 placement remains Proposed (ADR-0001). |

## Evidence status

- Implemented in `jamswift-robot-bridge` 0.1.0 (uncommitted): 199 tests passed
  locally on Windows; Ruff clean. Not on CI; Ubuntu unverified.
- Mock end-to-end with AI Core on temporary loopback ports: busy rejection, stop
  preemption, duration completion and owner-disconnect stop observed (mock only).
- ROS 2 adapter not implemented; Windows ↔ WSL2 connectivity unverified.

## Consequences

- Positive: framing survives split and coalesced TCP reads; stop has a dedicated
  path; safe defaults on disconnect.
- Negative: a client must keep its control connection open for the whole motion.
- Negative: dedup memory is lost on Bridge restart.

## Open questions

- Push telemetry in a future version.
- Whether a shared local secret is needed between AI Core and the Bridge in
  addition to loopback binding (ADR-0002 open question; still open).
