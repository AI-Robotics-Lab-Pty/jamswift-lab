# ADR-0007: Consumer-Side Protocol Mirror in AI Core

- Status: Accepted (implemented, owner validation pending)
- Date: 2026-12-17
- Deciders: Project Owner
- Tracking: `jamswift-lab` issue #1 (LAB-01); AI-03 (issue not yet created)

## Context

ADR-0003 makes the Robot Bridge the owner of its protocol schema and forbids a
shared code library without a new ADR. AI Core still needs to encode requests
and validate responses.

## Decision

1. AI Core keeps a **minimal consumer-side mirror** in `ai_core.robot.protocol`:
   framing, request envelope builder and strict response parser, pinned to
   protocol `0.1`. It does not re-implement Bridge-side validation; it only
   enforces what AI Core sends and what it accepts back.
2. AI Core copies the Bridge golden examples into
   `jamswift-ai-core/tests/contract/bridge_v0_1/`. Contract tests check that the
   requests AI Core builds equal the example requests and that every example
   response parses.
3. AI Core also pre-validates robot commands with the same provisional limits
   (0.10 m/s, 1.0 rad/s, 3000 ms) so invalid input never reaches the Bridge. The
   Bridge remains the deciding validation point (ADR-0002).
4. No package dependency between the repositories.

## Update procedure

When the Bridge publishes a new protocol version:

1. The Bridge updates `docs/protocol.md`, its examples and its changelog.
2. AI Core copies the new examples into a new `tests/contract/bridge_v<x_y>/`
   directory, updates `ai_core.robot.protocol`, and runs the contract tests.
3. The interface registry and the [compatibility matrix](../compatibility-matrix.md)
   are updated in the same change set.

## Consequences

- Positive: repositories stay independently installable; drift is caught by
  contract tests.
- Negative: the fixtures are a deliberate copy and must be refreshed by hand.
