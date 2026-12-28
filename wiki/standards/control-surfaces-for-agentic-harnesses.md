---
type: standard
title: Control Surfaces for Agentic Harnesses
description: Standardized policy decision and enforcement interfaces regulating agent
  execution, context exposure, tool invocation hooks, and administrative lifecycle
  controls.
resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/2026-11-30.md
tags:
- standard
- security
- harness
- control-surfaces
- policy
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:20:17.624612+00:00'
sources:
- id: evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217
  resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/2026-11-30.md
  author: Alex Frazer
  last_modified: '2026-12-09T09:00:52-05:00'
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10
  resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-12-09T09:00:52-05:00'
---

# Overview
Control Surfaces for Agentic Harnesses defines standardized interfaces and boundary hooks through which external policy engines, security controls, and administrators inspect and regulate agent runtime activity.[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217] The specification establishes requirements for agent execution environments to expose runtime context, lifecycle state, and pre-tool execution hooks to policy decision points (PDPs) and policy enforcement points (PEPs).[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217]

# Architecture / Specification
The control surfaces standard defines integration points across the harness and adjacent infrastructure boundaries:[^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]
- **Context Inspection Hooks**: Mandatory execution hooks exposing prompt and context state prior to external tool calls (such as Model Context Protocol dispatches) to evaluate potential context poisoning or unauthorized skill execution.[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217]
- **Policy Enforcement Interception**: Interfaces connecting harness execution with [Agent Gateway](../resources/agentgateway.md) proxies, identity validation services, and isolated execution sandboxes.[^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]
- **Containment and Out-of-Band Controls**: Administrative control hooks supporting execution pausing, policy revocation, and emergency [kill-switch](../patterns/kill-switch.md) actuation.[^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]

# Lifecycle History
Originally proposed in PR #45, the specification underwent cross-working-group review between the drafting Agent Harness working group proposal and the [Security and Privacy Working Group](../working-groups/security-and-privacy.md).[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217] Following consensus that harness control surfaces constitute a core security discipline, the deliverable was adopted by the Security and Privacy Working Group under the leadership of Alex Frazer.[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217]

# References
- [Security and Privacy Working Group PR #45](https://github.com/aaif/wg-security-and-privacy/pull/45)

[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/2026-11-30.md
[^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/README.md
