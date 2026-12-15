---
type: standard
title: Control Surfaces for Agentic Harnesses
description: Interoperability standard defining lifecycle hook interfaces, context
  exposure, and external authorization checkpoints inside agent execution harnesses.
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
  at: '2026-12-15T08:05:12.735234+00:00'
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
Control Surfaces for Agentic Harnesses is an interoperability standard defining normative lifecycle hook interfaces and authorization interceptors within agent runtime environments [^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]. It formalizes how execution harnesses must expose full session context to external Policy Enforcement Points (PEP) and Policy Decision Points (PDP) prior to dispatching actions or tool invocations [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].

# Architecture / Specification
The standard defines boundary hooks and context exposure interfaces that harnesses must implement:
- **Pre-Tool Call Hooks**: Interception points triggered prior to tool execution (such as Model Context Protocol or CLI tool dispatches), exposing caller context, memory state, and intended arguments so policy engines can verify safety and detect context poisoning [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].
- **Lifecycle Interceptors**: Deterministic checkpoints binding runtime execution to out-of-band controls, including [kill-switch](../patterns/kill-switch.md) mechanisms, gateway mediation, and sandbox boundaries [^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10].
- **Context Exposure Requirements**: Standardized interfaces mandating that harnesses serialize and present complete context to policy evaluation logic, preventing uninspected direct tool dispatch [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].

# Lifecycle History
The standard was introduced as PR #45 by Alex Frazer in November 2026 [^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]. Following review by participants of the proposed Agent Harness workstream, ownership was formally retained and assigned to the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) in November 2026, establishing it as an active deliverable [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].

[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/2026-11-30.md
[^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/README.md
