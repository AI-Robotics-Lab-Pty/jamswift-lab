Local-First Development Workflow
Project: JamSwiftDev AI & Robotics Lab
Scope: All four repositories
Tracking: jamswift-lab #2 (LAB-02)
Status: Proposed for Project Owner review
Principles
Local First · Cloud When Needed · Modular by Design.

Use the existing local inference service for suitable work, external assistants for architecture and complex engineering, and human approval for consequential decisions. Do not spend money on APIs, add tools or models, expose private services, or use physical robots without authorization. Code quality and merge decisions remain with the Project Owner.
Responsibilities and permissions
Role	Responsibility	Permission boundary
JamSwiftDev	Project direction, quality review, test validation, approval	Final decision authority
ChatGPT	Architecture, research, roadmap, issues, documentation and acceptance criteria	Propose and coordinate; do not merge or close work without approval
Claude Code	Complex implementation, integration, debugging and tests	Approved issue and feature branch only; no automatic merge
Local AI	Bounded auxiliary coding, test design, documentation and log analysis	Minimal necessary context; no arbitrary shell, secrets, Git writes or uncontrolled robot actions
Task routing policy
1. Read the issue, confirm dependencies and acceptance criteria, and inspect existing files.
2. Identify what can be deterministic (scripts, lint, tests) before requesting model inference.
3. When available, delegate small, well-defined tasks to a local agent. Fit context, output budget, and timeout to the task. Inspect the final result and its completion status.
4. Escalate ambiguous or complex engineering to Claude Code or architectural decisions to ChatGPT with only the necessary files, logs and requirements.
5. Request explicit owner approval before paid API use, cloud fallback, new dependencies/models, or scope expansion. Never perform automatic cloud fallback.
The local router and MCP adapter are planned, not implemented. Do not claim delegation is working until integration tests prove it. Proposed initial implementation: a bounded, serial task queue and a single llama.cpp service with one model loaded at a time.
Local inference policy
- Default endpoint: http://127.0.0.1:8080/v1; discover exact model IDs from GET /models, and use POST /chat/completions relative to the base URL.
- Existing platform: Windows 11, AMD RX 9070 XT (16 GB VRAM), 32 GB RAM, Vulkan llama.cpp; keep the existing one-model configuration.
- Initial speed measurements: Qwen 2.5 Coder 14B 62.65 tokens/s; Qwen 3.5 9B 94.46 tokens/s; GPT-OSS 20B 172.32 tokens/s. The last two reached the 1,024-token limit, so speed alone does not establish suitability or code quality. A follow-up GPT-OSS request used a 4,096-token limit and measured 18.48 s end-to-end (prompt cache present).
- Select models by successful task completion, owner-reviewed quality, total latency and resource use rather than raw tokens/s alone. No permanent role assignment until evaluated.
- Treat empty or truncated final output as incomplete. Bound retries, never loop indefinitely, and distinguish reasoning from final content.
- Track measured tokens, cache usage, inference time, end-to-end latency, and errors when available. Record resource observations separately. Do not invent savings or infer cloud token usage from local token counts.
Development and review loop
1. Create or reuse an approved feature branch; never commit directly to main. Preserve existing work.
2. Propose the implementation plan, scope, dependencies, and tests; obtain owner approval for code changes.
3. Implement the smallest maintainable change. Use Python 3.12, type hints, pytest, and Ruff. Keep code, commits, and technical documentation in English; communicate with the owner in Spanish.
4. Run local checks. Mock inference for standard CI; real GPU/network tests must be opt-in and explicitly reported.
5. Prepare a pull request with issue reference, changes, test evidence, risks, and remaining work. Use Conventional Commits.
6. The owner reviews and validates code. No merge, issue closure, status changes, or release without approval.
Data and safety
Only share the minimum necessary code or logs with agents. Remove secrets, credentials, personal data, and unrelated repository context. Treat model outputs as data and validate them before use. Keep inference and transport services private. Validate all virtual robot commands through Robot Bridge; enforce bounded actions, timeouts and safe-stop behavior. Do not bypass approval or sandbox boundaries.
Acceptance and next steps
- This document defines responsibilities, permission boundaries, routing, and token-saving policies for LAB-02. Owner review and repository integration are required before closure.
- First implementation: AI-01 (local inference client).
- Follow-up: AI-02 (task routing), then local MCP integration and robot bridge work.
- Assess actual effectiveness after implementing the router; revise policies based on reproducible results, not assumed savings.
