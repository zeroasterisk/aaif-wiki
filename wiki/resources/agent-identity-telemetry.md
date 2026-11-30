---
type: resource
title: Agent Identity and Accountability Telemetry
description: Telemetry data model and convention proposal binding agent identity spans
  to accountable principal audit records across asynchronous execution boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/75
tags:
- observability
- telemetry
- identity
- accountability
- tracing
- opentelemetry
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:34:01.500991+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-75
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/75
  author: MarcMolas
  last_modified: '2026-11-12T20:50:28+00:00'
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
Agent Identity and Accountability Telemetry defines vendor-neutral OpenTelemetry semantic conventions and architectural patterns for attributing autonomous agent operations to an accountable principal.[^evt-wg-observability-and-traceability-pr-75] Developed within the [Observability & Traceability Working Group](../working-groups/observability-and-traceability.md) in coordination with the [Security & Privacy Working Group](../working-groups/security-and-privacy.md) and [Identity & Trust Working Group](../working-groups/identity-and-trust.md), the framework introduces the `agent.accountability.*` attribute group to decouple telemetry spans from sensitive authorization records.[^evt-wg-observability-and-traceability-pr-75] [^evt-wg-identity-and-trust-issue-30]

The architecture resolves the privacy and boundary hazards of leaking raw principal credentials into distributed tracing pipelines by separating trace spans from private audit evidence retained within deciding trust domains.[^evt-wg-observability-and-traceability-pr-75] [^evt-wg-observability-and-traceability-pr-76]

# Architecture / Specification
The specification defines targeted semantic conventions, span-to-record references, and trace lifecycle representations:

## Accountability Attributes
Under the `agent.accountability.*` namespace, spans capture verification outcomes without exposing underlying credentials:[^evt-wg-observability-and-traceability-pr-75]
- `agent.accountability.result`: Outcome of the authorization and identity check at the boundary.
- `agent.accountability.ref`: A private span-to-record reference linking the span to the deciding party's internal audit record. The reference does not resolve outside the deciding party and is never exported outside that party's trust domain.[^evt-wg-observability-and-traceability-pr-75]
- `agent.accountability.assurance`: The assurance tier or verification level verified for the identity claim.[^evt-wg-observability-and-traceability-pr-75]

## Asynchronous Queue Tracing
Telemetry models formalize execution states across synthetic asynchronous queues:[^evt-wg-observability-and-traceability-pr-76]
- **Dispatch Refusal:** Distinguishes an explicit boundary refusal from an authorization check that failed to run.
- **Post-Dispatch Revocation:** Traces how authorization revocation occurring after queue dispatch propagates through synthetic worker loops without breaking trace causality.[^evt-wg-observability-and-traceability-pr-76]

## Sanitization and Cross-Hop Delegation
Four redaction rules co-owned with the Security & Privacy Working Group govern data egress across trust boundaries, preventing telemetry baggage leakage.[^evt-wg-observability-and-traceability-pr-75] [^evt-wg-observability-and-traceability-pr-76] Furthermore, cross-hop principal continuity requires dedicated delegation evidence managed by the [Identity & Trust Working Group](../working-groups/identity-and-trust.md), as telemetry attributes function strictly as correlation handles rather than portable delegation proofs.[^evt-wg-identity-and-trust-issue-30]

# Lifecycle History
The accountability attribute group and redaction rules were initially drafted in PR #75 as contributions to issue #50.[^evt-wg-observability-and-traceability-pr-75] Attribution fields and synthetic asynchronous trace examples were introduced in PR #76, with cross-hop delegation requirements formally escalated to the Identity & Trust Working Group in issue #30.[^evt-wg-observability-and-traceability-pr-76] [^evt-wg-identity-and-trust-issue-30]

[^evt-wg-identity-and-trust-issue-30]: https://github.com/aaif/wg-identity-and-trust/issues/30
[^evt-wg-observability-and-traceability-pr-75]: https://github.com/aaif/wg-observability-and-traceability/pull/75
[^evt-wg-observability-and-traceability-pr-76]: https://github.com/aaif/wg-observability-and-traceability/pull/76
