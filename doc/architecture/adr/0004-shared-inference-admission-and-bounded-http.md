# ADR-0004: Shared Inference Admission and Bounded Concurrent HTTP

- Status: Accepted (implemented in `jamswift-ai-core` 0.2.0, owner validation pending)
- Date: 2026-12-17
- Deciders: Project Owner
- Tracking: `jamswift-lab` issue #1 (LAB-01); AI-02 (issue not yet created)

## Context

The workstation runs one llama.cpp server with one loaded model at a time
(16 GB VRAM). AI-01 served HTTP from a single thread, so `/health` blocked during
a generation. AI-02 adds a task queue, and robot endpoints need a stop path that
works while inference is running. A client-side HTTP timeout does not stop the
computation inside llama.cpp.

## Decision

1. **One `InferenceAdmission` per AI Core process.** It is shared by the router
   worker and by `POST /api/v1/chat`, so two inferences can never overlap.
   States: `idle`, `busy`, `recovering`.
2. **Direct chat never waits.** It acquires the admission without blocking. If
   the admission is busy or recovering, or tasks are queued, chat returns
   `409 INFERENCE_BUSY` / `409 INFERENCE_RECOVERING`. Queued tasks therefore
   cannot be starved by chat.
3. **Single worker, bounded FIFO queue.** Tasks are executed one at a time. A full
   queue returns `503 QUEUE_FULL`. No automatic retries and no cloud fallback.
4. **Ambiguous timeout → `recovering`.** After an `UPSTREAM_TIMEOUT` the
   admission enters `recovering` and refuses new inference (chat and task
   submission return 409). Queued tasks stay queued and expire normally. Neither
   elapsed time nor a successful `GET /models` clears the state. Recovery
   requires a human: confirm llama.cpp is idle (or restart it), then restart
   AI Core.
5. **Upstream activity signals are not trusted yet.** Whether llama.cpp
   `GET /slots` is enabled and meaningful in the installed router mode is
   **Unverified**. AI Core does not call it. An automatic recovery path needs a
   new decision based on owner evidence.
6. **Bounded concurrent HTTP.** `ThreadingHTTPServer` with
   `API_MAX_CONCURRENT_REQUESTS` (2-64) connection slots. One slot is reserved
   for priority routes (`/health`, `/api/v1/router/status`,
   `/api/v1/robot/status`, `/api/v1/robot/stop`). When every slot is taken the
   acceptor answers `503 SERVER_BUSY` immediately.
7. **Model switching is separate per path.** `ROUTER_ALLOW_MODEL_SWITCH=false`
   (tasks never load another model: they end as `needs_human` /
   `MODEL_NOT_LOADED`); `API_ALLOW_MODEL_SWITCH=true` keeps AI-01 manual model
   selection for chat, subject to the same admission.

## Evidence status

- Implemented locally in `jamswift-ai-core` 0.2.0 (uncommitted): local Windows
  run 583 passed, 4 skipped; Ruff clean. Includes concurrency tests over real
  loopback sockets (status responsive during a blocked inference; 409; 503).
- Not yet run in GitHub Actions. Not validated against the live llama.cpp
  server. Owner Insomnia validation pending.

## Consequences

- Positive: no overlapping GPU work; status and stop remain reachable during
  inference; predictable 409/503 semantics.
- Negative: after an ambiguous timeout the operator must intervene; all router
  state is in memory and lost on restart.
- Negative: slow or idle clients can hold connection slots for up to the 10 s
  socket timeout.

## Alternatives considered

- Cooldown timer after a timeout: rejected, it can overlap with a still-running
  generation.
- Treating `GET /models` success as proof of idleness: rejected, it does not
  prove the generation finished.
- Queueing chat requests behind tasks: rejected, chat is an interactive manual
  tool and must fail fast.
