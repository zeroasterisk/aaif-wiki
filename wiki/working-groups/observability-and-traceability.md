---
type: working-group
title: Observability & Traceability Working Group
description: AAIF technical working group establishing vendor-neutral agent telemetry
  models, trace representations, and OpenTelemetry standards.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/91b9b2a6d19736816db2d4511ec9c43ec83894d8/reporting/2026-10-report.md
tags:
- governance
- working-group
- observability
- telemetry
- tracing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:43:42.562082+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/91b9b2a6d19736816db2d4511ec9c43ec83894d8/reporting/2026-10-report.md
  author: Matt Lee
  last_modified: '2026-12-01T09:15:04+00:00'
---

# Overview
The Observability & Traceability Working Group (WG Observability & Traceability) establishes vendor-neutral telemetry specifications, causal trace representations, and operational observability standards for AI agent systems across the Agentic AI Foundation (AAIF)[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]. Co-chaired by Pavan Sudheendra (Cisco) and Matthew Lee (Datadog), the group develops standards aligning runtime execution spans, interaction boundaries, and multi-turn agent activities with OpenTelemetry and related telemetry ecosystems[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].

# Architecture / Specification
The working group's technical scope spans several core tracks:

- **Agent Behavior Trace Model**: Standardizes hierarchical trace modeling for agent interactions, formalizing the concept of an operational "turn" and mapping internal reasoning, tool invocation, and handoffs into OpenTelemetry-compatible schemas[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].
- **Cross-Boundary Observability**: Evaluates telemetry continuity across protocol, network, and harness boundaries, including Model Context Protocol (MCP) servers, agent-to-agent (A2A) interfaces, and AI gateways[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].
- **Gap Analysis & Industry Benchmarking**: Systematically tests production coding agents (including Claude Code, Codex, GitHub Copilot CLI, Qwen Code, Factory Droid, Mistral Vibe, OpenHands, and Goose) and SDKs (including OpenAI Agents SDK, Google ADK, and Claude Agent SDK) against OpenTelemetry standards to identify functional tracing gaps[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].

# Lifecycle History
- **July 2026**: Published Working Methods & Process deliverable and established living documents for Prior Work Survey and Use Case Inventory[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].
- **September 2026**: Upstream taxonomy integration delivered seven core observability terms into the foundational taxonomy[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].
- **October 2026**: Delivered first cuts of the OpenTelemetry Gap Analysis (evaluating eight coding agents, three agent SDKs, and AI gateways) and the Agent Behavior Trace Model recommendation defining turn representation, submitted to the OpenTelemetry GenAI SIG[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]. Guidance contributed upstream to the Agentic Resource Discovery specification[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].

[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]: https://github.com/aaif/wg-observability-and-traceability/blob/91b9b2a6d19736816db2d4511ec9c43ec83894d8/reporting/2026-10-report.md
