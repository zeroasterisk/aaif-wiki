---
type: standard
title: Agent Behavior Trace Model
description: Vendor-neutral telemetry model and conformance framework validating causal
  execution flows across continuity, tool calls, approvals, and effects.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/81dc934a316e97895677257cdc0977f5c3498ea2/reporting/2026-09-report.md
tags:
- standard
- observability
- opentelemetry
- tracing
- causal-flows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:26:15.312771+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/81dc934a316e97895677257cdc0977f5c3498ea2/reporting/2026-09-report.md
  author: Pavan Sudheendra
  last_modified: '2026-10-27T05:12:49+00:00'
---

# Overview
The Agent Behavior Trace Model is an open telemetry model and conformance framework designed to capture causal execution flows and operational decisions across agentic systems [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869]. Developed under the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), the model resolves telemetry gaps and structural inconsistencies across current OpenTelemetry GenAI implementations [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869].

# Architecture / Specification
The trace model framework targets four fundamental execution questions [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869]:
1. **Continuity**: Correlating multi-turn reasoning steps, sessions, and child delegations across distributed process boundaries.
2. **Calls and Retries**: Recording invocation semantics, backoff cycles, and error recovery transitions across model and tool interactions.
3. **Approvals**: Formally capturing human-in-the-loop decisions, policy approvals, and authorization gates.
4. **Effects**: Tracking state mutations, external tool side effects, and environment changes.

Rather than defining an abstract specification de novo, the project uses an evidence-driven implementation methodology centered on [Goose](../resources/goose.md) as its primary reference implementation [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869]. Captured telemetry traces from real-world agent runs are evaluated to identify gaps in OpenTelemetry attributes, span schemas, and session identifiers, producing upstream enhancement proposals backed by empirical data [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869].

# Lifecycle History
The execution plan for the trace model was merged in September 2026 following empirical reviews indicating that major coding agents and SDKs exhibit disjointed span hierarchies, divergent session IDs, and no standardized convention for recording approvals [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869]. A baseline capture rig using Goose was deployed in late September 2026 to generate initial comparative trace evidence [^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869].

[^evt-wg-observability-and-traceability-file-60f28464dd94-2a91d869]: https://github.com/aaif/wg-observability-and-traceability/blob/81dc934a316e97895677257cdc0977f5c3498ea2/reporting/2026-09-report.md
