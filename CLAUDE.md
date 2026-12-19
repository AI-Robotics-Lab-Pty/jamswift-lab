# JamSwiftDev AI & Robotics Lab

## Project mission
Build a modular, local-first AI and virtual robotics research laboratory.

## Repository organization
GitHub organization: AI-Robotics-Lab-Pty

- jamswift-lab: architecture, documentation and project coordination.
- jamswift-ai-core: local inference, AI agents and orchestration.
- jamswift-robotics: ROS 2, Webots and virtual robotics.
- jamswift-robot-bridge: TCP sockets, JSON protocols and robotic communication.

## Development environment
- Windows 11
- WSL 2 / Ubuntu 24.04
- AMD Radeon RX 9070 XT — 16 GB VRAM
- 32 GB RAM
- 1 TB NVMe SSD
- Python 3.12
- ROS 2 Jazzy
- Webots
- llama.cpp with Vulkan
- Docker Desktop
- Git and GitHub

## Team responsibilities
- Project Owner: JamSwiftDev.
- ChatGPT: architecture, research, project management, drafts GitHub issues (the owner creates them) and technical review.
- Claude Code: complex software implementation, debugging and integration.
- Local AI agents: auxiliary coding, unit tests, documentation, log analysis and repetitive tasks.
- An authorized master session (MASTER-01) may coordinate the four repositories from the parent workspace.

## Local-first strategy
- Prefer local AI inference whenever practical.
- Delegate suitable tasks to local agents.
- Avoid unnecessary cloud API requests.
- Do not install additional models or tools without approval.
- Avoid loading multiple large models simultaneously.
- Escalate complex tasks only when local agents cannot complete them reliably.

## Development standards
- Write code and technical documentation in English.
- Explain implementation decisions to the owner in Spanish.
- Use modular architecture and clear interfaces.
- Follow Conventional Commits and Semantic Versioning.
- Use Python type hints, pytest and Ruff.
- Develop on main only.
- The Project Owner performs all Git and GitHub write operations (commits, pushes, merges, branches, issues and pull requests).
- Review existing files before modifying them.

## Security
- Follow the principle of least privilege.
- Avoid unnecessary sudo commands.
- Never expose API keys, credentials or GitHub tokens.
- Keep local AI and robotics services private.
- Do not enable paid APIs or additional services without approval.
- Validate all AI-generated robotic commands.
- Robotics must remain entirely virtual for now.

## Current milestone
Validate the AI Core and Robot Bridge mock integration, then prepare the ROS 2 adapter with Webots.

## Known technical considerations
- ROS 2 and Webots communication has been established.
- The e-puck simulation has been tested.
- Webots and ROS 2 controller versions require compatibility review.
- Local AI models are already available.
- AI Core task routing and the Robot Bridge with a mock adapter are implemented; owner validation is pending.
- The ROS 2 adapter and end-to-end AI to Webots motion are not implemented.

## Workflow
1. Read the assigned GitHub issue.
2. Review existing code and documentation.
3. Propose an implementation plan.
4. Delegate suitable tasks to local agents when available.
5. Implement and test changes.
6. Prepare a checkpoint with a suggested commit message for the owner.
7. Wait for owner approval.

## Philosophy
Local First. Cloud When Needed. Modular by Design.