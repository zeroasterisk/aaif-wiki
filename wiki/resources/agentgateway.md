---
type: resource
title: AgentGateway
description: Open-source traffic mediation and policy enforcement proxy managing MCP
  and agent-to-agent communications.
resource: https://github.com/aaif/aaif-landscape/pull/17
tags:
- proxy
- gateway
- mcp
- a2a
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T06:49:56.809977+00:00'
sources:
- id: evt-aaif-landscape-pr-17
  resource: https://github.com/aaif/aaif-landscape/pull/17
  author: sboysel
  last_modified: '2026-06-24T20:15:47+00:00'
---

# Overview

AgentGateway is an open-source traffic mediation and policy enforcement proxy designed to govern Model Context Protocol (MCP) and agent-to-agent (A2A) communications [^evt-aaif-landscape-pr-17]. The project provides mediation infrastructure between autonomous agents, client interfaces, and backend tooling.

# Architecture / Specification

AgentGateway functions as a control plane proxy that intercepts, evaluates, and routes communications across protocol boundaries. It validates agent payloads, enforces execution policies, and logs boundary telemetry during tool invocation and inter-agent coordination sessions.

# Lifecycle History

AgentGateway was added to the official [Agentic AI Landscape](../resources/agentic-ai-landscape.md) in pull request #17 as an AAIF member project [^evt-aaif-landscape-pr-17].

[^evt-aaif-landscape-pr-17]: https://github.com/aaif/aaif-landscape/pull/17
