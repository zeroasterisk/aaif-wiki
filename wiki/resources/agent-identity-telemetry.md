---
type: resource
title: Agent Identity Telemetry
description: Telemetry conventions and data models binding agent spans, delegation
  depth, and refusal states across asynchronous execution boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/76
tags:
- telemetry
- identity
- observability
- tracing
- delegation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:57:12.622959+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-76
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/76
  author: wlad232
  last_modified: '2026-11-14T10:09:49+00:00'
- id: evt-wg-identity-and-trust-issue-30
  resource: https://github.com/aaif/wg-identity-and-trust/issues/30
  author: MarcMolas
  last_modified: '2026-11-12T20:51:03+00:00'
---

# Overview
The Agent Identity Telemetry convention specifies OpenTelemetry-compatible attribute schemas and span conventions that bind autonomous AI agent execution traces to verified identity contexts, delegation hierarchies, and authorization decisions[^evt-wg-observability-and-traceability-pr-76]. The specification establishes explicit boundaries between lightweight operational telemetry and non-repudiable audit evidence, defining how trace correlation handles bridge asynchronous processing queues while leaving cryptographic attestation to external evidence layers[^evt-wg-observability-and-traceability-pr-76][^evt-wg-identity-and-trust-issue-30].

# Architecture / Specification
The telemetry convention defines runtime span structures, baggage filtering rules, and lifecycle edge states across distributed agent workflows:
- **Identity and Attribution Spans**: Standardized attributes record agent identity identifiers, acting principal identifiers, delegation depth, and runtime execution contexts, distinguishing approved operational span attributes from internal audit evidence retained by policy decision points[^evt-wg-observability-and-traceability-pr-76].
- **Asynchronous Queue Propagation**: Tracing models capture synthetic queue dispatches and explicitly separate task dispatch refusal from post-dispatch revocation events, ensuring unexecuted or revoked agent attempts remain traceable across worker boundaries[^evt-wg-observability-and-traceability-pr-76].
- **Boundary Filtering and Baggage**: Enforces strict redaction policies on trace baggage crossing trust boundaries to prevent leakage of credentials or sensitive session contexts while preserving causal parentage[^evt-wg-observability-and-traceability-pr-76].
- **Multi-Hop Evidence Demarcation**: Telemetry traces provide correlation handles connecting distinct hops across systems, but do not self-attest continuous principal custody or verify identifier translations across trust boundaries, leaving cross-hop verification to identity and trust frameworks[^evt-wg-identity-and-trust-issue-30].

# Lifecycle History
Initiated under issue #50 in the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), with pull request #76 introducing asynchronous trace examples, dispatch refusal semantics, and revocation handling[^evt-wg-observability-and-traceability-pr-76]. Cross-group coordination with the [Identity and Trust Working Group](../working-groups/identity-and-trust.md) in issue #30 established the boundary between telemetry correlation references and multi-hop delegation proofs[^evt-wg-identity-and-trust-issue-30].

# References
- Working group: [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md)
- Working group: [Identity and Trust Working Group](../working-groups/identity-and-trust.md)
- Related standard: [Agent Behavior Trace Model](../standards/agent-behavior-trace-model.md)
- Related taxonomies: [Identity](../taxonomy/identity.md), [Principal](../taxonomy/principal.md), [Action Record](../taxonomy/action-record.md)

[^evt-wg-identity-and-trust-issue-30]: https://github.com/aaif/wg-identity-and-trust/issues/30
[^evt-wg-observability-and-traceability-pr-76]: https://github.com/aaif/wg-observability-and-traceability/pull/76
