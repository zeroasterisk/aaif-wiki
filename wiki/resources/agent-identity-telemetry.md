---
type: resource
title: Agent Identity Telemetry
description: Telemetry data model and convention proposal binding agent identity spans,
  delegation depth, and principal attributes across distributed OpenTelemetry traces.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/50
tags:
- observability
- telemetry
- opentelemetry
- identity
- baggage
- traceability
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:55:12.860768+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-50
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/50
  author: npgovintarajan
  last_modified: '2026-09-10T17:27:43+00:00'
---

# Overview
Agent Identity Telemetry is a collaborative specification and implementation initiative led by the [Observability & Traceability Working Group](../working-groups/observability-and-traceability.md)—with cross-review from the [Security & Privacy](../working-groups/security-and-privacy.md) and [Identity & Trust](../working-groups/identity-and-trust.md) Working Groups—standardizing conventions, context propagation rules, and redaction boundaries for agent identity across distributed traces, metrics, and logs.[^evt-wg-observability-and-traceability-issue-50]

# Architecture / Specification
The specification defines mechanisms to propagate and correlate identity across asynchronous dispatch loops, streaming model completions, job queues, and tool sandboxes:[^evt-wg-observability-and-traceability-issue-50]
- **Span Semantic Conventions**: Introduces structured OpenTelemetry attributes including `agent.id`, `agent.role`, `agent.invocation_id`, `agent.principal.type`, and `agent.delegation_depth`.[^evt-wg-observability-and-traceability-issue-50]
- **W3C Baggage Propagation**: Defines context baggage rules that ensure principal attribution and invocation context persist across asynchronous non-HTTP boundaries.[^evt-wg-observability-and-traceability-issue-50]
- **Data Sanitization and Storage Boundaries**: Enforces strict demarcation between general APM telemetry sinks and privileged audit logs, prohibiting sensitive materials such as bearer tokens, private keys, payload signatures, and direct user identifiers from entering public observability pipelines.[^evt-wg-observability-and-traceability-issue-50]
- **Sampling and Cardinality Controls**: Formulates guidelines to mitigate telemetry cardinality explosion resulting from high-frequency agent tool calls and dynamic subagent spawning.[^evt-wg-observability-and-traceability-issue-50]
- **Causal Lineage Architecture**: Details reference trace models mapping causal links from initial user request through orchestrator agents, subagents, and downstream tools or MCP endpoints.[^evt-wg-observability-and-traceability-issue-50]

The framework references the W3C Trace Context and Baggage specifications, OpenTelemetry Semantic Conventions, token claim structures from `aauth.dev`, and the OpenID AuthZEN MCP binding (`COAZ-MCP-binding`).[^evt-wg-observability-and-traceability-issue-50]

# Lifecycle History
The specification workstream was initiated in the Observability & Traceability Working Group under Issue #50 to establish an OpenTelemetry semantic convention proposal, validate baggage propagation across asynchronous agent loops, and conduct a two-week security review cycle.[^evt-wg-observability-and-traceability-issue-50]

[^evt-wg-observability-and-traceability-issue-50]: https://github.com/aaif/wg-observability-and-traceability/issues/50
