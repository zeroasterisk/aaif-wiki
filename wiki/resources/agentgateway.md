---
type: resource
title: AgentGateway
description: Open-source traffic mediation and policy enforcement proxy managing MCP
  and agent-to-agent communication.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/30
tags:
- gateway
- proxy
- mcp
- traffic-mediation
- control-plane
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:54:02.215910+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-30
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/30
  author: asish-singh
  last_modified: '2026-10-11T18:18:09+00:00'
---

# Overview
AgentGateway is an open-source traffic mediation and policy enforcement proxy designed to manage Model Context Protocol (MCP) and agent-to-agent (A2A) network interactions[^evt-ws-taxonomy-landscape-pr-30]. As an AAIF member project, it acts as an intermediary control plane governing tool calls, data filtering, and agent routing[^evt-ws-taxonomy-landscape-pr-30].

# Architecture / Specification

## Landscape Classification
In the [Agentic AI Landscape](../resources/agentic-ai-landscape.md), AgentGateway is positioned within the proposed **Gateways & Control Planes** subcategory under Agent Runtimes, Frameworks & Workflow Orchestration[^evt-ws-taxonomy-landscape-pr-30]. This classification distinguishes network-level routing and policy interception from agent framework runtimes that compose prompt execution logic[^evt-ws-taxonomy-landscape-pr-30].

## Intermediary Mediation
AgentGateway operates out-of-band or inline between agent harnesses and downstream tool servers:
- Mediates requests across disparate communication protocols.
- Applies runtime policy-as-code and schema enforcement before requests reach target services.
- Intercepts and logs telemetry across agent communication boundaries.

# References
- [Agentic AI Landscape](../resources/agentic-ai-landscape.md)
- [Taxonomy and Landscape Working Group](../working-groups/taxonomy-and-landscape.md)
- [Agent MCP Server Boundary](../resources/agent-mcp-server-boundary.md)

[^evt-ws-taxonomy-landscape-pr-30]: https://github.com/aaif/ws-taxonomy-landscape/pull/30
