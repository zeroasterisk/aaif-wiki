---
type: resource
title: Agent Observability Prior Work Landscape
description: Comparative landscape survey analyzing open specifications, protocols,
  and control plane projects informing AAIF agent observability.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/31
tags:
- observability
- telemetry
- prior-work
- standards
- a2a
- agentgateway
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
The Agent Observability Prior Work Landscape is a structured research document curated by the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) tracking open standards, runtimes, and network proxies relevant to agent telemetry[^evt-wg-observability-and-traceability-pr-31].

# Architecture / Specification
The catalog analyzes existing tools across tracing depth, protocol coverage, and verification capabilities. Recent assessments incorporate two AAIF hosted projects[^evt-wg-observability-and-traceability-pr-31]:

- **Agent-to-Agent (A2A)**: Joined AAIF in August 2026 as the agent-to-agent interoperability protocol layer[^evt-wg-observability-and-traceability-pr-31]. While A2A v1.0 introduced signed agent cards to advertise agent identity and declared skills, verifying card claims against observed runtime behavior remains an unresolved challenge[^evt-wg-observability-and-traceability-pr-31].
- **AgentGateway**: A solo.io contribution joined in June 2026 providing mediation and governance over MCP and A2A network flows[^evt-wg-observability-and-traceability-pr-31]. It operates as an enforcement point capable of generating structured telemetry for agent interactions across major cloud provider environments[^evt-wg-observability-and-traceability-pr-31].

The landscape identifies an unclaimed "evidence layer" gap between identity-card declarations, proxy mediation, and runtime verification that emerging specifications must address[^evt-wg-observability-and-traceability-pr-31].

[^evt-wg-observability-and-traceability-pr-31]: https://github.com/aaif/wg-observability-and-traceability/pull/31
