# ADR-0003: Interface Ownership and Compatibility Governance

- Status: Accepted
- Date: 2026-12-17
- Deciders: Project Owner (JamSwiftDev)
- Tracking: `jamswift-lab` issue #1 (LAB-01)

## Context

Four repositories exchange data across HTTP, TCP/JSON and ROS 2 interfaces. If
schemas are copied between repositories, they drift. If no one owns
compatibility rules, breaking changes reach consumers unannounced.

## Decision

1. **Each provider owns its canonical schemas.** The repository that serves an
   interface defines, versions and tests its schema:
   - AI Core HTTP API → `jamswift-ai-core`
   - Robot Bridge protocol → `jamswift-robot-bridge`
   - ROS 2 robot interfaces → `jamswift-robotics`
2. **`jamswift-lab` owns governance**: the interface registry, ownership rules
   and the compatibility policy below. It does not hold canonical schemas;
   examples here are illustrative only.
3. **Manual validation procedures** that span repositories belong in
   `jamswift-lab`.
4. **Sanitized Insomnia collections** belong in the HTTP provider repository
   (`jamswift-ai-core`).

## Compatibility policy

- Interfaces follow Semantic Versioning, independent of the repository release
  version when needed.
- While an interface is `0.y.z`, minor bumps may break compatibility; consumers
  pin an exact version.
- From `1.0.0`:
  - Patch: no schema change.
  - Minor: additive and backward-compatible only (new optional fields, new
    command types). Consumers ignore unknown fields.
  - Major: breaking change. Requires an ADR or ADR update in `jamswift-lab`,
    an entry in the provider's changelog and a coordinated consumer update.
- Providers reject messages with an unsupported major version with an explicit
  error, never by silent fallback.
- The interface registry in
  [repository boundaries](../repository-boundaries.md#interface-registry) is
  updated in the same change set that introduces or retires an interface.

## Consequences

- Positive: one source of truth per interface; clear review responsibility.
- Positive: consumers can detect incompatibility at runtime through the version
  field.
- Negative: cross-repository changes need coordination across pull requests in
  different repositories.

## Open questions

- Schema format per interface (for example OpenAPI for HTTP, JSON Schema for
  the Bridge). To be decided by each provider and recorded in the registry.
- Whether to add automated contract tests between AI Core and the Bridge.
