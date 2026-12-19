# ADR-0001: Hybrid Windows 11 / WSL2 Runtime Placement

- Status: Accepted
- Date: 2026-12-17
- Deciders: Project Owner (JamSwiftDev)
- Tracking: `jamswift-lab` issue #1 (LAB-01)

## Context

The lab runs on one workstation: Windows 11, AMD Radeon RX 9070 XT (16 GB
VRAM), 32 GB RAM, WSL2 Ubuntu 24.04. llama.cpp uses the Vulkan backend on the
AMD GPU. ROS 2 Jazzy targets Ubuntu 24.04. Webots provides a native Windows
build with GPU rendering. ROS 2 with Webots has already been demonstrated in
this environment.

## Decision

| Component | Host | Status |
| --- | --- | --- |
| AI Core | Windows 11 | Accepted |
| llama.cpp with Vulkan | Windows 11 | Accepted, implemented |
| Webots R2027a | Windows 11 | Accepted, demonstrated |
| Insomnia | Windows 11 | Accepted |
| ROS 2 Jazzy | WSL2 Ubuntu 24.04 | Accepted, demonstrated |
| Robot Bridge | WSL2 Ubuntu 24.04 | Proposed |

Rationale:

- Inference and AI Core stay next to the native Vulkan GPU driver, avoiding GPU
  passthrough into WSL2.
- Webots stays native on Windows for rendering performance.
- ROS 2 Jazzy runs on its supported platform, Ubuntu 24.04.
- Placing the Robot Bridge in WSL2 keeps it in the same network namespace and
  middleware domain as ROS 2, so the Bridge can be a native ROS 2 node. The only
  link that crosses the Windows/WSL2 boundary on the robotics path is then
  AI Core → Bridge over TCP.

## Evidence status

- WSL2 networking mode (NAT or mirrored): **Unverified**.
- Cross-boundary reachability of `127.0.0.1:8765` from Windows: **Unverified**.
- Current ROS 2 + Webots baseline: **Demonstrated**, pending re-verification.

## Consequences

- Positive: each workload runs on its best-supported platform.
- Negative: AI Core → Bridge traffic crosses the Windows/WSL2 boundary.
  Behavior depends on the WSL2 networking mode:
  - NAT mode: Windows can usually reach WSL2 listeners on `localhost` through
    localhost forwarding; WSL2 cannot reach Windows services on `127.0.0.1`.
  - Mirrored mode: loopback works in both directions.
  This general behavior must be confirmed on this workstation before BR-01
  integration.
- GPU shared between Webots and llama.cpp; contention is unmeasured.
- The Bridge host and port must be configuration values, not hard-coded, so the
  placement can change without code changes.

## Alternatives considered

- Everything in WSL2: requires GPU access for Vulkan inference and Webots inside
  WSL2; not pursued.
- Robot Bridge on Windows: would move the boundary crossing to Bridge → ROS 2
  (DDS across Windows/WSL2), which is harder to configure than one TCP link.
  Kept as a fallback if WSL2 networking blocks the proposed placement.

## Open questions

- Which WSL2 networking mode is configured, and is it the one to keep?
- Exact `webots_ros2` version compatible with Webots R2027a and ROS 2 Jazzy.

## Status update (2026-12-17)

The decision is unchanged. For the MVP, the Project Owner decided (D8) to run the
Robot Bridge with its mock adapter on Windows loopback (example
`127.0.0.1:8765`). Placement of the Bridge in WSL2 remains **Proposed** until the
WSL2 networking mode and cross-boundary reachability are verified. Host and port
are configuration values in both repositories, as required above.
