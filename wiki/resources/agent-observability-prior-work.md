---
type: resource
title: Agent Observability Prior Work Landscape
description: Comparative landscape survey analyzing open specifications, control planes,
  and boundary telemetry across the agentic ecosystem.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/31
tags:
- observability
- telemetry
- landscape
- control-plane
- evidence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:34:55.961852+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-31
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/31
  author: narko4u
  last_modified: '2026-09-19T04:53:51+00:00'
- id: evt-wg-observability-and-traceability-issue-36
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/36
  author: narko4u
  last_modified: '2026-09-19T04:54:01+00:00'
---

# Overview

The Agent Observability Prior Work landscape catalog maintains a comprehensive review of existing standards, telemetry frameworks, and execution substrates relevant to agentic tracing.[^evt-wg-observability-and-traceability-pr-31] It identifies structural capabilities across distributed tracing specifications, gateway mediation proxies, and kernel-level instrumentation, while tracking unsolved gaps in agent provenance and independent verification.

# Architecture / Specification

Recent landscape revisions evaluate runtime boundary components and external evidence sources across two primary axes:

- **Hosted Interoperability and Control Substrates**: A2A joined the AAIF in August 2026 as a hosted agent-to-agent protocol, introducing signed agent cards whose operational behavior must be verified against runtime claims.[^evt-wg-observability-and-traceability-pr-31] In parallel, [agentgateway](../resources/agentgateway.md) joined in June 2026 to mediate Model Context Protocol (MCP) and A2A network traffic, serving as a boundary policy enforcement point.[^evt-wg-observability-and-traceability-pr-31]
- **Control-Plane Telemetry as an Evidence Source**: Gateway, proxy, and container boundary telemetry provide independent observation paths that do not rely on self-reported agent instrumentation.[^evt-wg-observability-and-traceability-issue-36] Evidence is evaluated along two dimensions:
  1. *Observation Source*: Where the signal originated (agent runtime, tool boundary, gateway/proxy, or external system).[^evt-wg-observability-and-traceability-issue-36]
  2. *Observation Relationship*: The epistemic relation to an agent assertion (direct observation, corroborating, contradictory, or derived).[^evt-wg-observability-and-traceability-issue-36]
- **Reconciliation Model**: Boundary telemetry resolves agent self-reports against external witnesses into three explicit states: agreement, contradiction, or absence of independent evidence.[^evt-wg-observability-and-traceability-issue-36]

# Lifecycle History

Merged updates under PR #31 integrated A2A and solo.io agentgateway into the survey's hosted project directory and detailed assessment sections.[^evt-wg-observability-and-traceability-pr-31] Theme 10 and Open Question 9 track the formalization of control-plane telemetry semantics to distinguish independently witnessed boundaries from unverified agent self-assertions.[^evt-wg-observability-and-traceability-issue-36]

[^evt-wg-observability-and-traceability-issue-36]: https://github.com/aaif/wg-observability-and-traceability/issues/36
[^evt-wg-observability-and-traceability-pr-31]: https://github.com/aaif/wg-observability-and-traceability/pull/31
