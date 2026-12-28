---
type: resource
title: Cross-Boundary Observability Model
description: Multi-layer coordination model and evidence-backed gap register evaluating
  telemetry propagation, causal continuity, and failure modes across agent boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/80
tags:
- observability
- telemetry
- a2a
- gap-register
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:18:33.882583+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-80
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/80
  author: 91pavan
  last_modified: '2026-12-06T17:18:30+00:00'
- id: evt-wg-observability-and-traceability-issue-81
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/81
  author: 91pavan
  last_modified: '2026-12-06T17:21:52+00:00'
---

# Overview

The Cross-Boundary Observability Model provides an architectural framework and empirical gap register for assessing telemetry propagation, identity preservation, and causal continuity across heterogeneous agent execution boundaries. Maintained by the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), the model systematically evaluates documented interface specifications against observable runtime implementations.

# Architecture / Specification

## Evidence-Backed Gap Register

The model incorporates an empirical gap register that tracks boundary observability questions across three explicit dimensions [^evt-wg-observability-and-traceability-issue-81]:
- **Documented Specification Coverage**: What existing protocols (e.g., A2A, OpenTelemetry) formally specify [^evt-wg-observability-and-traceability-issue-81].
- **Demonstrated Implementation Behavior**: What empirical telemetry captures during reproducible failure runs [^evt-wg-observability-and-traceability-issue-81].
- **Actionable Ownership**: The specific working group, maintainer, or standard body equipped to resolve identified gaps [^evt-wg-observability-and-traceability-issue-81].

When implementation behavior has not been tested via isolated repro fixtures, it is explicitly cataloged as unverified rather than assumed to be compliant [^evt-wg-observability-and-traceability-issue-81].

## A2A Task Continuity and Callback Redelivery

A critical evaluation scenario concerns Agent-to-Agent ([A2A](../taxonomy/agent-to-agent.md)) caller restarts during asynchronous task lifecycles [^evt-wg-observability-and-traceability-issue-80][^evt-wg-observability-and-traceability-issue-81]. When a caller restarts and receives duplicate terminal callback updates from a peer, exported telemetry must enable operators to distinguish between one task with redelivered status notifications versus multiple independent task executions [^evt-wg-observability-and-traceability-issue-80].

Telemetry models must explicitly distinguish between **task ID correlation** and **verified causal continuity** [^evt-wg-observability-and-traceability-issue-80][^evt-wg-observability-and-traceability-issue-81]. If trace linkage relies strictly on a shared identifier without causal span context, telemetry readers must classify the event relationship as correlated rather than asserting causal execution [^evt-wg-observability-and-traceability-issue-80].

# References

- [Agent-to-Agent](../taxonomy/agent-to-agent.md)
- [Agent Behavior Trace Model](../standards/agent-behavior-trace-model.md)
- [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md)

[^evt-wg-observability-and-traceability-issue-80]: https://github.com/aaif/wg-observability-and-traceability/issues/80
[^evt-wg-observability-and-traceability-issue-81]: https://github.com/aaif/wg-observability-and-traceability/issues/81
