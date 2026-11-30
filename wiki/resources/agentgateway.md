---
type: resource
title: AgentGateway
description: Open-source traffic mediation and policy enforcement proxy managing MCP
  and A2A communications as an operational control point.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/31
tags:
- gateways
- mcp
- a2a
- observability
- traffic-control
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:02:29.790385+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-31
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/31
  author: narko4u
  last_modified: '2026-09-19T04:53:51+00:00'
---

# Overview
AgentGateway is an open-source traffic mediation and policy enforcement proxy contributed by solo.io that joined the Agentic AI Foundation (AAIF) in June 2026[^evt-wg-observability-and-traceability-pr-31]. It manages traffic across both Model Context Protocol (MCP) and Agent-to-Agent (A2A) interfaces, serving as an inline enforcement and telemetry point for agentic interactions[^evt-wg-observability-and-traceability-pr-31].

# Architecture / Specification
AgentGateway operates as an intermediary control plane deployable directly across cloud marketplaces including AWS, Azure, and GCP[^evt-wg-observability-and-traceability-pr-31]. In multi-agent architectures, it sits on communication paths between autonomous agents, client harnesses, and tool providers to execute traffic routing, rate limiting, and policy checks[^evt-wg-observability-and-traceability-pr-31].

In the observability and telemetry landscape, AgentGateway functions as a primary network-level enforcement point[^evt-wg-observability-and-traceability-pr-31]. While protocols like [A2A](../taxonomy/agent-to-agent.md) standardize identity structures like signed agent cards, runtime verification of declared capabilities remains an open problem; AgentGateway provides an interception surface where boundary observations can be captured and verified against runtime claims[^evt-wg-observability-and-traceability-pr-31].

[^evt-wg-observability-and-traceability-pr-31]: https://github.com/aaif/wg-observability-and-traceability/pull/31
