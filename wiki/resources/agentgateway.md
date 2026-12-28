---
type: resource
title: AgentGateway
description: Open-source traffic mediation and policy enforcement proxy managing Model
  Context Protocol and agent-to-agent communications with OAuth authorization and
  per-tool access controls.
resource: https://github.com/aaif/wg-security-and-privacy/issues/62
tags:
- gateway
- mcp
- proxy
- security
- authorization
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:25:37.060605+00:00'
sources:
- id: evt-wg-security-and-privacy-issue-62
  resource: https://github.com/aaif/wg-security-and-privacy/issues/62
  author: Adharshd
  last_modified: '2026-12-23T07:55:06+00:00'
---

# Overview
AgentGateway is an open-source traffic mediation, protocol routing, and policy enforcement proxy designed for multi-agent architectures, Model Context Protocol (MCP) server integration, and Agent-to-Agent (A2A) communications [^evt-wg-security-and-privacy-issue-62]. The gateway intercepts inbound and outbound agent network traffic to enforce authentication, role-based tool authorization, and protocol compliance across diverse deployment environments.

# Architecture / Specification
AgentGateway provides core governance and runtime isolation primitives for agentic tool use and inter-agent coordination:

- **Deployment Topologies**: Operates both as a Kubernetes-native ingress/service mesh component and in standalone server environments without requiring cluster orchestration [^evt-wg-security-and-privacy-issue-62].
- **Protocol Mediation**: Native termination, proxying, and translation for Model Context Protocol (MCP) and Agent-to-Agent (A2A) message exchanges [^evt-wg-security-and-privacy-issue-62].
- **Identity and Authorization**: Integrates OAuth-based authentication following the MCP Authorization specification, enabling fine-grained, per-tool access authorization policies rather than blanket endpoint access [^evt-wg-security-and-privacy-issue-62].
- **Maturity and Releases**: Reached general availability (GA) production readiness with version 1.0.0 in March 2026, advancing through regular release increments such as version 1.8.1 [^evt-wg-security-and-privacy-issue-62].

In the context of the [Security and Privacy Working Group](../working-groups/security-and-privacy.md)'s [Agentic AI Security Best Practices Guide](../guidelines/agentic-ai-security-best-practices.md), AgentGateway implements the gateway policy enforcement pattern, mediating between agent runtimes and untrusted or privileged backend tools.

# Lifecycle History
- **2026-03-16**: AgentGateway v1.0.0 released as production-ready general availability (GA) [^evt-wg-security-and-privacy-issue-62].
- **2026-12-01**: AgentGateway v1.8.1 released with standalone operational support and enhanced MCP authorization examples [^evt-wg-security-and-privacy-issue-62].
- **2026-12-08**: Security and Privacy WG intake issue logged to align the security best practices feature matrix with GA maturity status [^evt-wg-security-and-privacy-issue-62].

# References
- AgentGateway standalone documentation and MCP authorization specifications [^evt-wg-security-and-privacy-issue-62].

[^evt-wg-security-and-privacy-issue-62]: Issue #62, wg-security-and-privacy, https://github.com/aaif/wg-security-and-privacy/issues/62
