---
type: resource
title: Agent to Tool Local CLI Observability Boundary
description: Telemetry propagation model and specification mapping direct Agent-to-Tool
  execution across local CLI subprocess boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/35
tags:
- observability
- opentelemetry
- cli
- tools
- tracing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:32:43.553719+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-35
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/35
  author: fangxiu-wf
  last_modified: '2026-09-19T04:53:44+00:00'
- id: evt-wg-observability-and-traceability-issue-29
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/29
  author: 91pavan
  last_modified: '2026-09-19T04:53:41+00:00'
---

# Overview
The Agent to Tool Local CLI Observability Boundary defines telemetry propagation, span ownership, and context inheritance when an AI agent runtime invokes tools realized as local command-line subprocesses [^evt-wg-observability-and-traceability-pr-35]. It establishes concrete mappings across eight cross-boundary observability dimensions while distinguishing canonical semantic tool dispatches from operating system process lifecycles [^evt-wg-observability-and-traceability-issue-29].

# Architecture / Specification
The boundary model separates semantic agent tool invocations from their underlying process executions [^evt-wg-observability-and-traceability-pr-35]:
- **Context Propagation**: Utilizes the OpenTelemetry environment-variable context carrier Release Candidate specification alongside W3C Trace Context and W3C Baggage to propagate trace state across process forks without custom serialization formats [^evt-wg-observability-and-traceability-pr-35].
- **Span Topology and Ownership**: Coordinates standard GenAI `execute_tool` spans with runtime CLI execution spans. For detached or asynchronous background jobs, the boundary specifies OpenTelemetry Span Links rather than synchronous parent-child nesting to maintain decoupled causal graphs [^evt-wg-observability-and-traceability-pr-35].
- **Span-ID Pre-execution Reservation**: Adopts pilot implementation patterns reserving child span identifiers before process dispatch to trace initialization failures and process crashes [^evt-wg-observability-and-traceability-pr-35].
- **Evidence and Security Integrity**: Treats attestation and tamper evidence as cross-cutting concerns that bind execution arguments, environment parameters, and tool outputs [^evt-wg-observability-and-traceability-pr-35].

Cross-references include the overall [cross-boundary observability model](../resources/cross-boundary-observability-model.md) and standardized [OpenTelemetry](../resources/opentelemetry.md) conventions.

# Lifecycle History
Originally identified in the working group's gap assessment [^evt-wg-observability-and-traceability-issue-29], the local CLI realization was codified and merged in PR #35 as the primary concrete case study for direct agent tool invocations [^evt-wg-observability-and-traceability-pr-35].

[^evt-wg-observability-and-traceability-issue-29]: https://github.com/aaif/wg-observability-and-traceability/issues/29
[^evt-wg-observability-and-traceability-pr-35]: https://github.com/aaif/wg-observability-and-traceability/pull/35
