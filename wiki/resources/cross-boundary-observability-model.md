---
type: resource
title: Cross-Boundary Observability Model
description: Multi-layer coordination model and gap register standardizing agent observability
  building blocks across protocol boundaries and distributed trace contexts.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/83
tags:
- observability
- telemetry
- opentelemetry
- tracing
- protocols
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:20:34.446909+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-83
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/83
  author: zaynelt
  last_modified: '2026-12-15T23:43:29+00:00'
---

# Overview
The Cross-Boundary Observability Model defines the telemetry architecture, context-propagation semantics, and instrumentation abstractions required to trace agentic execution across heterogeneous runtime environments.[^evt-wg-observability-and-traceability-issue-83] Maintained by the `../working-groups/observability-and-traceability.md`, the model maps interaction stages across agent-to-tool, agent-to-agent, and model boundaries while identifying semantic gaps in upstream standards such as `../resources/opentelemetry.md`.

# Architecture / Specification
To normalize telemetry across protocols such as Model Context Protocol (MCP), Agent-to-Agent (A2A), and REST/gRPC without coupling to a single vendor format, the model defines six canonical telemetry building blocks.[^evt-wg-observability-and-traceability-issue-83]

## Telemetry Building Blocks

| Building Block | Semantic Purpose | Current OpenTelemetry Representation | OpenTelemetry Gaps |
|---|---|---|---|
| `span` | Bounded execution segment with start and end boundaries. | Span | Standardized naming conventions for tool-call operations. |
| `async` | Asynchronous execution persisting after the caller context detaches. | Disjoint spans with trace links or events. | Lacks standardized representation for detached agent execution. |
| `state` | Discrete status transitions across lifecycle stages (e.g., submitted, running, completed). | Span events or span attributes. | No canonical state-machine schema across systems. |
| `flow` | Causal lineage connecting distinct units of work across processes or organization boundaries. | Distributed context propagation and span links. | Undefined transmission mechanisms across non-HTTP protocol layers. |
| `instant` | Isolated point-in-time event or marker. | Span event | Consistent schema for agent operational events. |
| `counter` | Monotonic or gauge measurement (e.g., token consumption, tool retry attempts). | Metric | Contextual association between metrics and specific retry spans. |

## Protocol Trace Mapping and Gaps
When modeling interactions like tool invocations and delegation:
- **MCP Tool Calls**: Traced as a `span` → `flow` → `span` sequence using the `_meta` field for context propagation, but lacking agreed-upon span naming conventions.
- **Retries**: When tool calls fail and retry, capturing each attempt within parent spans requires standardized attempt indexing and causal linking between attempts.
- **Asynchronous Delegation**: In multi-agent handoffs with immediate acceptance responses, trace models must determine whether caller spans close upon acceptance or remain linked to downstream completion.

# References
- Working Group: `../working-groups/observability-and-traceability.md`
- Upstream Telemetry Substrate: `../resources/opentelemetry.md`
- Trace Specification: `../standards/agent-behavior-trace-model.md`
- Focus Group Tracking: WG Observability Issue #83 [^evt-wg-observability-and-traceability-issue-83]

[^evt-wg-observability-and-traceability-issue-83]: https://github.com/aaif/wg-observability-and-traceability/issues/83
