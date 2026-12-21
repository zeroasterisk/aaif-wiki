---
type: resource
title: Agent Identity Telemetry
description: Telemetry conventions and data models binding agent spans, delegation
  depth, and refusal states across distributed traces.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/75
tags:
- telemetry
- observability
- opentelemetry
- identity
- tracing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:08:03.147180+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-75
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/75
  author: MarcMolas
  last_modified: '2026-11-12T20:50:28+00:00'
---

# Overview
Agent Identity Telemetry defines standardized observability conventions, span attributes, and contextual references that bind distributed trace spans to autonomous agent identities and accountable principals. Maintained by the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), these conventions enable operational auditing, provenance tracking, and policy verification across multi-agent workflows.

# Architecture / Specification

## Accountability Attribute Group
Under active working document specifications [^evt-wg-observability-and-traceability-pr-75], the `agent.accountability.*` namespace introduces structured metadata linking execution spans to responsible principals:
- `agent.accountability.result`: Operational outcome of authorization and identity policy checks during agent invocation.
- `agent.accountability.reference`: A local span-to-record identifier (`agent.accountability.ref`) referencing the full authorization and policy decision record behind an action [^evt-wg-observability-and-traceability-pr-75].
- `agent.accountability.assurance`: Level of cryptographic or evidentiary guarantee supporting the principal identity assertion.

## Reference Boundary and Trust Domains
To maintain security boundaries, `agent.accountability.ref` is defined as a span-to-record pointer constrained by strict domain isolation [^evt-wg-observability-and-traceability-pr-75]:
1. The reference does not resolve outside the deciding authority's local domain.
2. The reference must not be exported across foreign trust domains without explicit translation or filtering.
3. Telemetry schemas coordinate with OpenTelemetry GenAI semantic conventions regarding the standardization of reference attributes [^evt-wg-observability-and-traceability-pr-75].

## Redaction and Sanitization Rules
In coordination with the [Security and Privacy Working Group](../working-groups/security-and-privacy.md), four core redaction rules govern accountability telemetry to prevent sensitive credential and PII leakage during trace export [^evt-wg-observability-and-traceability-pr-75].

# Lifecycle History
- **PR #75**: Proposed `agent-identity-accountability-attributes.md` introducing the `agent.accountability.*` attribute group, domain-bounded span references, and cross-working-group redaction requirements [^evt-wg-observability-and-traceability-pr-75].

[^evt-wg-observability-and-traceability-pr-75]: aaif/wg-observability-and-traceability PR #75, "docs: agent identity in telemetry, the accountable principal".
