---
type: resource
title: Agent Identity Telemetry
description: Telemetry conventions, semantic attribution fields, and async trace specifications
  binding agent spans, delegation chains, and refusal states across boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/76
tags:
- observability
- telemetry
- identity
- delegation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:10:27.216663+00:00'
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
Agent identity telemetry standardizes the semantic attributes and distributed tracing conventions needed to represent agent identity, delegation depth, execution refusals, and authorization status across execution boundaries [^evt-wg-observability-and-traceability-pr-76]. It defines how observability traces record agent attribution while distinguishing operational span attributes from verifiable audit evidence [^evt-wg-identity-and-trust-issue-30].

# Architecture / Specification

## Attribution Fields and Asynchronous Traces
The telemetry specification defines explicit identity attribution attributes on agent execution spans [^evt-wg-observability-and-traceability-pr-76]:
- **Span Attribution vs. Audit Records**: Decouples lightweight runtime trace fields passed in distributed context from heavy cryptographic evidence and audit logs retained by deciding authorities [^evt-wg-observability-and-traceability-pr-76].
- **Asynchronous Lifecycle Events**: Models execution states across asynchronous message queues, explicitly capturing pre-dispatch refusals versus post-dispatch revocations [^evt-wg-observability-and-traceability-pr-76].
- **Refusal Distinction**: Formally differentiates between an explicit security/policy refusal and a policy evaluation check that did not run [^evt-wg-observability-and-traceability-pr-76].

## Cross-Boundary Delegation and Correlation
At trust boundaries and intermediate hops, trace context provides correlation handles rather than authoritative proof of principal continuity [^evt-wg-identity-and-trust-issue-30]:
- **Correlation vs. Evidence**: Distributed tracing context links hops via identifiers, but cannot self-attest continuous principal delegation without external evidence references [^evt-wg-identity-and-trust-issue-30].
- **Trust Boundary Translation**: Where agent identifiers are translated or mapped across administrative boundaries, identity telemetry records cross-references to accountable root certificates and delegation chains governed by the [Identity and Trust Working Group](../working-groups/identity-and-trust.md) [^evt-wg-identity-and-trust-issue-30].

# Lifecycle History
Initiated within the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) under PR #76 (updating issue #50) to introduce identity attribution schemas, test vectors for asynchronous dispatch queues, and export/baggage constraints [^evt-wg-observability-and-traceability-pr-76]. Harmonized with cross-working-group delegation requirements articulated in Identity and Trust issue #30 [^evt-wg-identity-and-trust-issue-30].

[^evt-wg-identity-and-trust-issue-30]: https://github.com/aaif/wg-identity-and-trust/issues/30
[^evt-wg-observability-and-traceability-pr-76]: https://github.com/aaif/wg-observability-and-traceability/pull/76
