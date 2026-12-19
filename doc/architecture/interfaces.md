# Interfaces

Summary of the contracts between the lab components. This page is an index:
**the owning repository's document is canonical** (ADR-0003). When this summary
and a canonical document disagree, the canonical document wins and this page must
be corrected.

## Ownership registry

| Interface | Owner | Canonical source | Version | Status |
|---|---|---|---|---|
| llama.cpp OpenAI-compatible API (`/v1/models`, `/v1/chat/completions`) | Upstream llama.cpp (consumed by AI Core) | `jamswift-ai-core/docs/inference-client.md` | upstream, unpinned | Implemented, Demonstrated by owner in AI-01 |
| AI Core local HTTP API | `jamswift-ai-core` | `jamswift-ai-core/docs/local-api.md` | `/api/v1`, package 0.2.0 | Implemented, owner validation pending |
| AI Core task router | `jamswift-ai-core` | `jamswift-ai-core/docs/task-router.md` | package 0.2.0 | Implemented, owner validation pending |
| AI Core robot gateway endpoints | `jamswift-ai-core` | `jamswift-ai-core/docs/robot-gateway.md` | `/api/v1/robot/*`, package 0.2.0 | Implemented (mock integration), owner validation pending |
| Robot Bridge TCP protocol | `jamswift-robot-bridge` | `jamswift-robot-bridge/docs/protocol.md` + `examples/messages/` | protocol `0.1`, package 0.1.0 | Implemented with mock adapter, owner validation pending |
| Robot Bridge safety rules | `jamswift-robot-bridge` | `jamswift-robot-bridge/docs/safety.md` | 0.1.0 | Implemented with mock adapter |
| ROS 2 command and telemetry interfaces | `jamswift-robotics` | `jamswift-robotics/docs/ros2-interfaces.md`, `docs/telemetry-contract.md` | draft | Proposed |
| Runtime environment facts (ROS 2, Webots, e-puck) | `jamswift-robotics` | `jamswift-robotics/docs/runtime-verification.md`, `docs/environment.md` | — | Unverified until owner evidence is recorded |

## AI Core HTTP API (summary)

Loopback only. JSON bodies. Every response carries `X-Request-ID` and
`X-Correlation-ID`.

| Method | Path | Auth | Priority slot | Success |
|---|---|---|---|---|
| GET | `/health` | — | yes | 200 |
| GET | `/api/v1/models` | — | no | 200 |
| POST | `/api/v1/chat` | — | no | 200 |
| POST | `/api/v1/tasks` | — | no | 202 |
| GET | `/api/v1/tasks/{task_id}` | — | no | 200 |
| GET | `/api/v1/router/status` | — | yes | 200 |
| GET | `/api/v1/robot/status` | — | yes | 200 (also when the Bridge is down: `reachable=false`) |
| GET | `/api/v1/robot/telemetry` | — | no | 200 |
| POST | `/api/v1/robot/commands` | Bearer token | no | 202 (acceptance, not completion) |
| POST | `/api/v1/robot/stop` | — (stop is never blocked by auth) | yes | 200 |

Task IDs match `task_[0-9a-f]{32}`. Task states: `queued`, `running`,
`succeeded`, `failed`, `expired`, `timed_out`, `needs_human`, `cancelled`.

## Robot Bridge TCP protocol v0.1 (summary)

See [ADR-0005](adr/0005-robot-bridge-protocol-v0-1.md) for the decisions and
`jamswift-robot-bridge/docs/protocol.md` for the normative text.

- Frame: 4-byte big-endian unsigned length + UTF-8 JSON object, 1-65536 bytes.
- Request envelope: `protocol`, `version`, `type`, `request_id`,
  `correlation_id`, `ttl_ms`, `payload`.
- Message types: `command` (`forward`, `backward`, `left`, `right`), `stop`,
  `status`, `telemetry`, `ping`.
- One response per request, in order; no unsolicited frames.
- AI Core usage: one persistent control connection; each stop on a new
  short-lived connection (lands on the reserved stop-only slot when the general
  slots are full).

## Identifier propagation

```text
HTTP client
  X-Request-ID      (optional, [A-Za-z0-9._-]{1,64}; generated req_<32 hex> if absent)
  X-Correlation-ID  (optional, same pattern; defaults to the request ID)
      │
      ▼
AI Core
  task.correlation_id = X-Correlation-ID of the submitting request
  Bridge request_id   = aic-<32 hex>   (new for every Bridge message)
  Bridge correlation_id = X-Correlation-ID of the HTTP request
      │
      ▼
Robot Bridge
  logs request_id + correlation_id; echoes both in the response
```

- Invalid client IDs are rejected (`400 INVALID_HEADER`) and never echoed.
- The Bridge `request_id` is the deduplication key; AI Core never reuses one.
- One correlation ID can therefore link an Insomnia request, AI Core logs and
  Bridge logs.

## Error semantics

| HTTP | Meaning in AI Core | Examples |
|---|---|---|
| 400 | Malformed request headers or JSON | `INVALID_JSON`, `INVALID_HEADER`, `INVALID_HOST` |
| 401 | Missing or wrong robot token (`WWW-Authenticate: Bearer`) | `UNAUTHORIZED` |
| 403 | Forbidden origin, or robot commands disabled | `ORIGIN_NOT_ALLOWED`, `ROBOT_COMMANDS_DISABLED` |
| 404 | Unknown route, model or task | `ROUTE_NOT_FOUND`, `MODEL_NOT_FOUND`, `TASK_NOT_FOUND` |
| 409 | **Conflict with current state** — retry may succeed later | `INFERENCE_BUSY`, `INFERENCE_RECOVERING`, `MODEL_SWITCH_NOT_ALLOWED`, `ROBOT_BUSY`, `ROBOT_COMMAND_STALE` |
| 413 / 415 / 422 | Body too large / wrong media type / invalid fields | `PAYLOAD_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE`, `INVALID_REQUEST`, `ROBOT_COMMAND_REJECTED` |
| 502 | Upstream answered with something unusable | `UPSTREAM_HTTP_ERROR`, `EMPTY_RESPONSE`, `TRUNCATED_RESPONSE`, `ROBOT_PROTOCOL_ERROR`, `ROBOT_BRIDGE_ERROR` |
| 503 | **Capacity or availability** | `SERVER_BUSY`, `QUEUE_FULL`, `SHUTTING_DOWN`, `UPSTREAM_UNAVAILABLE`, `ROBOT_BRIDGE_UNAVAILABLE` |
| 504 | Upstream did not answer in time | `UPSTREAM_TIMEOUT` (admission → `recovering`), `ROBOT_BRIDGE_TIMEOUT` (safe stop sent) |

Bridge → HTTP mapping is defined in `jamswift-ai-core/docs/robot-gateway.md`
(`ROBOT_BUSY`→409, `STALE_COMMAND`→409, validation codes→422, availability
codes→503, protocol codes→502, others→502).

Task failures that need a person end in `needs_human` with a reason:
`TRUNCATED_RESPONSE`, `EMPTY_RESPONSE`, `INCOMPLETE_RESPONSE`,
`MODEL_NOT_LOADED`, `MODEL_NOT_FOUND`, `RESULT_TOO_LARGE`.

## Timeouts and limits

Values in the "Example" column come from the committed `.env.example` files and
are not the owner's live configuration.

| Item | Where | Value / variable | Example |
|---|---|---|---|
| HTTP request body | AI Core | fixed 1 MiB | — |
| HTTP socket timeout | AI Core | fixed 10 s | — |
| Concurrent HTTP connections | AI Core | `API_MAX_CONCURRENT_REQUESTS` (2-64, one reserved for priority routes) | 8 |
| Upstream inference timeout | AI Core | `LLM_TIMEOUT_S` (chat), `ROUTER_TASK_TIMEOUT_S` (tasks) | 120 s / 300 s |
| Task queue size / queue TTL | AI Core | `ROUTER_QUEUE_MAX_SIZE`, `ROUTER_QUEUE_TTL_S` | 16 / 600 s |
| Result retention | AI Core | `ROUTER_RESULT_RETENTION_MAX`, `ROUTER_RESULT_TTL_S` | 100 / 3600 s |
| Task input / result size | AI Core | `ROUTER_MAX_INPUT_CHARS`, `ROUTER_MAX_RESULT_CHARS` | 32000 / 65536 chars |
| Router memory bound | AI Core | `queue_max×max_input + retention_max×max_result + max_input + max_result` | 7,163,136 chars |
| Shutdown grace | AI Core | `ROUTER_SHUTDOWN_GRACE_S` | 10 s |
| Bridge connect / IO timeout | AI Core | `ROBOT_BRIDGE_CONNECT_TIMEOUT_S`, `ROBOT_BRIDGE_IO_TIMEOUT_S` (≤ 30 s) | 2 s / 2 s |
| Robot command deadline | AI Core | `ROBOT_COMMAND_TTL_MS` (1-10000), measured from HTTP receipt; remaining budget sent as `ttl_ms` | 2000 ms |
| Frame size | Bridge | fixed 65536 bytes | — |
| General connections | Bridge | `BRIDGE_MAX_CONNECTIONS` + 1 reserved stop-only slot | 4 |
| Idle / frame timeout | Bridge | `BRIDGE_IDLE_TIMEOUT_S`, `BRIDGE_FRAME_TIMEOUT_S` | 30 s / 5 s |
| Motion limits | Both | hard caps 0.10 m/s, 1.0 rad/s, 3000 ms; Bridge config may only lower them | 0.10 / 1.0 / 3000 |
| Watchdog grace | Bridge | `BRIDGE_WATCHDOG_GRACE_MS` | 250 ms |
| Dedup memory | Bridge | `BRIDGE_DEDUP_CAPACITY` request IDs | 1024 |

The motion limits are provisional software limits (owner decision D10). They are
not validated against the Webots e-puck.

## Logging and redaction policy

- Log levels come from `.env` (`API_LOG_LEVEL`, `BRIDGE_LOG_LEVEL`).
- AI Core request lines contain: method, route template, status, request ID,
  correlation ID. Rejection lines add the error code and the request path.
- Never logged or returned: `Authorization` header values, the robot token,
  `LLM_API_KEY`, prompts, completions, request bodies, `.env` contents, absolute
  local paths.
- Error responses carry a stable `code`, a short message and safe `details`; no
  stack traces.
- Bridge logs are `event=<name> key=value` lines: session, `request_id`,
  `correlation_id`, message type, action, duration and result code; not
  payload dumps.
- The mock end-to-end run checked the logs for authorization material: none was
  found. Owner validation should repeat this check (see
  [manual validation](../validation/manual-validation-procedures.md)).
