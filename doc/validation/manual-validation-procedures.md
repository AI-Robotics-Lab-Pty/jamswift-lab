# Manual Validation Procedures

Cross-repository checklist for the Project Owner. Detailed request bodies and
Insomnia setup live in the owning repositories:

- AI Core: `jamswift-ai-core/docs/manual-validation.md`
- Robot Bridge: `jamswift-robot-bridge/docs/operations.md`
- Robotics runtime evidence: `jamswift-robotics/docs/runtime-verification.md` and
  `evidence/TEMPLATE.md`

Results move an item from "Implemented, owner validation pending" to
"Demonstrated" in [project-status.md](../architecture/project-status.md) only
after the owner records them.

## Rules

- Use the mock adapter only. No ROS 2 command integration and no simulation
  movement in these procedures.
- Keep the robot token in an Insomnia environment variable; do not export it.
- Record versions (commit SHA or "uncommitted"), date, and pass/fail per step.
  Do not paste tokens, `.env` contents or absolute paths into evidence.

## V0 — Preparation

| Step | Action | Expected |
|---|---|---|
| V0.1 | In each repository run `python -m ruff check .`, `python -m ruff format --check .`, `python -m pytest` in its own virtual environment | All pass |
| V0.2 | Update the AI Core local `.env` from `.env.example` (new `API_*`, `ROUTER_*`, `ROBOT_*` variables) | AI Core starts; any missing variable fails startup with a clear message |
| V0.3 | Confirm AI Core rejects command-line arguments | Exit code 2 |

## V1 — AI Core HTTP and S1 (no robot)

| Step | Request | Expected |
|---|---|---|
| V1.1 | `GET /health` | 200; admission `idle` |
| V1.2 | `GET /api/v1/router/status` | 200; queue, admission, limits |
| V1.3 | Any request with an `Origin` header | 403 `ORIGIN_NOT_ALLOWED` |
| V1.4 | `POST /api/v1/chat` without `Content-Type: application/json` | 415 |
| V1.5 | Request with `X-Correlation-ID: insomnia-check-1` | Header echoed in response; appears in AI Core log |
| V1.6 | Invalid `X-Request-ID` (e.g. contains a space) | 400 `INVALID_HEADER`; value not echoed |

## V2 — Inference admission (live llama.cpp, owner only)

| Step | Action | Expected |
|---|---|---|
| V2.1 | Submit a task (`POST /api/v1/tasks`) | 202 with `task_id` and `Location` |
| V2.2 | While it runs, `POST /api/v1/chat` | 409 `INFERENCE_BUSY` |
| V2.3 | While it runs, `GET /health` | 200 immediately |
| V2.4 | Poll `GET /api/v1/tasks/{task_id}` | `succeeded` or `needs_human` with a reason |
| V2.5 | Task naming a model that is not loaded | `needs_human` / `MODEL_NOT_LOADED`; no model switch |
| V2.6 (optional) | Force an upstream timeout with a very low `ROUTER_TASK_TIMEOUT_S` | Task `timed_out`; admission `recovering`; new chat/task → 409 `INFERENCE_RECOVERING`; cleared only after confirming llama.cpp idle and restarting AI Core |
| V2.7 (evidence) | Check whether llama.cpp `GET /slots` is enabled in router mode | Record result; AI Core does not use it |

## V3 — Robot gateway with mock Bridge

Start the Bridge (`BRIDGE_ADAPTER=mock`) and AI Core with
`ROBOT_COMMANDS_ENABLED=true` and a locally generated token.

| Step | Request | Expected |
|---|---|---|
| V3.1 | `GET /api/v1/robot/status` | 200, `reachable: true`, adapter `mock` |
| V3.2 | `POST /api/v1/robot/commands` without token | 401 with `WWW-Authenticate: Bearer` |
| V3.3 | Command with `linear_speed_mps: 0.2` | 422 (exceeds 0.10 m/s) |
| V3.4 | `forward`, 0.05 m/s, 1000 ms | 202, state `executing` |
| V3.5 | Second motion within 1 s | 409 `ROBOT_BUSY` |
| V3.6 | `GET /api/v1/robot/telemetry` during motion | `motion_state: moving`, odometry advancing, `simulated: true` |
| V3.7 | `POST /api/v1/robot/stop` (no token) | 200, `stopped` / `stop_command` |
| V3.8 | Short command, wait for duration | Telemetry shows `completed` / `duration_elapsed` |
| V3.9 | Start a 3000 ms command, then stop AI Core with Ctrl+C | Bridge `last_command` shows a stop |
| V3.10 | Stop the Bridge, then `GET /api/v1/robot/status` | 200, `reachable: false` |
| V3.11 | With `ROBOT_COMMANDS_ENABLED=false` send a command | 403 `ROBOT_COMMANDS_DISABLED` |
| V3.12 | Review both consoles | No token, `Authorization` value or `.env` content in logs |

## V4 — Runtime evidence (no movement)

Follow `jamswift-robotics/docs/runtime-verification.md` to record ROS 2 Jazzy,
Webots and e-puck driver versions and topic lists with the evidence template.
These records unblock BR-03 (ROS 2 adapter) planning; they do not authorize
movement.

## Reference: automated mock end-to-end run (MASTER-01)

Executed on temporary isolated loopback ports with the mock adapter and no
inference. Results matched V1.1, V3.1-V3.8 and the owner-disconnect case
(AI Core killed during motion → Bridge `stopped` / `client_disconnected`).
This is automated assistant evidence, not owner validation.
