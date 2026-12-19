# Issue Drafts

Drafts for the Project Owner (decision D9). None of these issues exist yet.
IDs are **proposed labels**, not issue numbers; the owner assigns numbers when
creating the issues. Before creating one, check that no equivalent issue exists.

Known existing issues referenced elsewhere: `jamswift-lab` #1 (LAB-01), #2
(LAB-02), #3 (LAB-03); `jamswift-robot-bridge` #1 (BR-01), #3 (BR-02),
#4 (BR-03), #5 (BR-04), #6 (BR-05), #7 (BR-06). AI-01's issue number in
`jamswift-ai-core` needs confirmation (see "Open inconsistencies" below).

---

## AI-02 — Task routing with shared inference admission

- Repository: `jamswift-ai-core`
- Labels (suggested): `enhancement`, `ai-core`
- Status of the work: Implemented locally in 0.2.0, uncommitted

**Context.** One llama.cpp server, one model at a time. AI-01 served HTTP from a
single thread. See `jamswift-lab` ADR-0004.

**Scope.** Bounded FIFO queue and single worker; task types coding, testing and
documentation mapped to configured models; shared `InferenceAdmission` with
`idle`/`busy`/`recovering`; bounded concurrent HTTP with priority routes; S1
header checks; `.env`-only configuration (CLI options removed).

**Acceptance criteria.**
- [ ] `POST /api/v1/tasks` → 202; `GET /api/v1/tasks/{id}` returns state and result.
- [ ] Chat during a running or queued task → 409 `INFERENCE_BUSY`.
- [ ] `/health` and `/api/v1/router/status` respond while inference runs.
- [ ] Upstream timeout → `recovering`; cleared only by AI Core restart.
- [ ] Router never switches models (`MODEL_NOT_LOADED` → `needs_human`).
- [ ] Ruff clean, tests pass on Windows and Ubuntu CI.
- [ ] Owner validation with Insomnia (V1, V2 in `jamswift-lab/doc/validation/manual-validation-procedures.md`).

**Out of scope.** Persistence, retries, cloud fallback, autonomous agents, MCP.

---

## AI-03 — Robot gateway in AI Core (mock integration)

- Repository: `jamswift-ai-core`
- Depends on: AI-02, `jamswift-robot-bridge` BR-02 and BR-04
- Status of the work: Implemented locally, uncommitted

**Scope.** `BridgeClient` (persistent control connection, separate stop
connection), consumer-side protocol v0.1 mirror with golden-example contract
tests (ADR-0007), `/api/v1/robot/{status,telemetry,commands,stop}`, Bearer token
for commands, disabled by default, safe stop on timeout and shutdown.

**Acceptance criteria.**
- [ ] Commands disabled by default; 401 without token; 403 when disabled.
- [ ] Limits 0.10 m/s, 1.0 rad/s, 3000 ms enforced before sending.
- [ ] Stop needs no token, uses a priority slot and a new connection.
- [ ] Bridge errors mapped as in `docs/robot-gateway.md`.
- [ ] Owner validation V3 with the mock Bridge.

**Out of scope.** ROS 2, Webots movement, AI-generated commands.

---

## LAB-04 — Verify WSL2 networking and Bridge placement

- Repository: `jamswift-lab` (procedure); evidence may live in `jamswift-robotics`
- Status: Proposed

**Scope.** Record WSL2 networking mode (NAT or mirrored); test loopback reachability
Windows → WSL2 and WSL2 → Windows with a mock listener; decide whether ADR-0001
placement of the Bridge in WSL2 is confirmed or amended.

**Acceptance criteria.**
- [ ] Evidence file with mode, commands and results (no personal paths).
- [ ] ADR-0001 status updated by the owner.

---

## RB-? — Record ROS 2 / Webots / e-puck runtime evidence

- Repository: `jamswift-robotics`
- Status: Proposed. Check existing robotics issues first; this may already be covered.

**Scope.** Use `docs/runtime-verification.md` and `evidence/TEMPLATE.md` to record
ROS 2 Jazzy, Webots and `webots_ros2` versions, the e-puck command topic and
message type, and the Python strategy for `rclpy` (decision D7). No movement
commands unless the owner authorizes them separately.

**Acceptance criteria.**
- [ ] Evidence recorded and reviewed by the owner.
- [ ] `docs/ros2-interfaces.md` updated from Proposed to verified facts where evidence exists.

---

## AI-04 — Verify llama.cpp slot status in router mode

- Repository: `jamswift-ai-core`
- Status: Proposed (evidence only)

**Scope.** With the owner's llama.cpp installation, check whether `GET /slots`
is enabled and whether it reports in-progress generation reliably in router
mode. Result informs a possible future automatic recovery (ADR-0004 follow-up).

**Acceptance criteria.**
- [ ] Recorded observation; no code change in this issue.

---

## LAB-05 — Decide on Bridge authentication beyond loopback

- Repository: `jamswift-lab` (ADR)
- Status: Proposed

**Scope.** Decide whether a shared local secret between AI Core and the Bridge
is required before the Bridge moves to WSL2 or before ROS 2 integration.
Open question from ADR-0002 and ADR-0005.

---

## Open inconsistencies to resolve when creating issues

- AI-01 issue number: `jamswift-ai-core/docs/inference-client.md` says issue #1;
  `jamswift-lab/doc/architecture/project-status.md` said issue #2. Not
  verifiable without GitHub access in this session.
- `jamswift-robot-bridge` issue #1 text (per that repository's instruction file)
  still asks for a feature branch and a PR; it predates decision D1.
- BR-03 (issue #4) is re-scoped in the Bridge README to a future human-reviewed
  Testing Agent experiment; the issue text may need an owner update.
