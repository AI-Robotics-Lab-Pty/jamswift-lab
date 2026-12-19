# Security and Resources

Security posture and resource budget of the local stack. This applies to one
owner-operated workstation; it is not a multi-user or internet-facing design.

## Threat model (MVP)

| Threat | Mitigation | Status |
|---|---|---|
| Another machine on the LAN reaches the services | AI Core and Bridge bind to loopback; non-loopback `API_HOST` / `BRIDGE_HOST` refused at startup | Implemented |
| A browser page attacks the loopback API (CSRF, DNS rebinding) | S1 checks: loopback `Host` with matching port; `Origin` present → 403; `Sec-Fetch-Site` cross-site/same-site → 403; JSON `Content-Type` required on POST (forces a CORS preflight that is never approved) | Implemented, owner validation pending |
| Request smuggling / ambiguous framing | `Transfer-Encoding` rejected; duplicate security headers → 400; checks run before the body is read | Implemented |
| Resource exhaustion through HTTP | Bounded connection slots, 1 MiB body cap, 10 s socket timeout, immediate 503 `SERVER_BUSY` | Implemented |
| Resource exhaustion through tasks | Bounded queue, input/result caps, bounded retention; memory bound formula in [interfaces.md](interfaces.md#timeouts-and-limits) | Implemented |
| Overlapping GPU inference | Single shared admission; `recovering` after ambiguous timeout | Implemented (ADR-0004) |
| A local process sends unwanted robot motion via AI Core | `ROBOT_COMMANDS_ENABLED=false` by default; Bearer token (32-256 printable ASCII) compared in constant time; strict allowlist and limits | Implemented |
| A local process talks to the Bridge directly | Loopback bind only; no Bridge authentication in v0.1 | Accepted risk for the MVP; open question in ADR-0002/0005 |
| Runaway motion | Duration cap, supervisor tick + independent watchdog, stop-on-disconnect, AI Core safe stop on timeout and shutdown | Implemented with mock adapter |
| Stop blocked by load | Priority HTTP slot, no token on stop, separate TCP connection, reserved stop-only Bridge slot | Implemented |
| Secret leakage | Secrets only in local `.env` (git-ignored); never logged or echoed; `.env.example` has empty token | Implemented; owner check pending |

Stop is deliberately unauthenticated: making the safe action harder is worse
than the risk of an unwanted stop in a virtual-only lab.

## Secrets handling

- Real values exist only in each repository's local `.env`, which is git-ignored.
  Assistants do not read or print it without explicit owner approval.
- `.env.example` files contain no credentials and keep robot commands disabled.
- The robot token is entered in Insomnia as an environment variable, not in a
  shared request; Insomnia exports must not contain it.
- A token can be generated locally, for example
  `python -c "import secrets; print(secrets.token_urlsafe(48))"`.

## Robotics safety boundary

Robotics remains entirely virtual. Motion through AI Core is limited to the
mock adapter until the Project Owner approves ROS 2 command integration. The
provisional limits (0.10 m/s, 1.0 rad/s, 3000 ms) are software limits, not
validated against the e-puck model.

## Resource budget

| Resource | Consumer | Budget rule |
|---|---|---|
| GPU (16 GB VRAM) | llama.cpp, one model at a time | One inference at a time through the admission; router never switches models (`ROUTER_ALLOW_MODEL_SWITCH=false`) |
| RAM (32 GB) | llama.cpp host memory, AI Core router, Webots | Router text memory is bounded (7,163,136 chars with example values); no on-disk persistence |
| CPU threads | AI Core | `API_MAX_CONCURRENT_REQUESTS` handler threads + 1 router worker |
| CPU threads | Bridge | `BRIDGE_MAX_CONNECTIONS` + 1 session threads, supervisor, watchdog |
| Ports | AI Core, Bridge, llama.cpp | From `.env`; examples 8000, 8765, 8080. Mock tests use temporary isolated ports |
| Disk | Logs | Console logging only; no log files written by default |

Webots and ROS 2 resource usage alongside inference is not measured yet
(verification backlog in [project-status.md](project-status.md)).
