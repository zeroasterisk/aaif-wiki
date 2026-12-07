---
type: standard
title: Control Surfaces for Agentic Harnesses
description: Standardized lifecycle hook, Policy Enforcement Point, and Policy Decision
  Point specification governing agent execution environments.
resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/2026-11-16.md
tags:
- security
- harness
- policy
- specification
- hooks
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:42:25.962631+00:00'
sources:
- id: evt-wg-security-and-privacy-file-046f0824f830-a24a7025
  resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/2026-11-16.md
  author: Alex Frazer
  last_modified: '2026-11-23T10:41:21-05:00'
---

# Overview
Control Surfaces for Agentic Harnesses is a draft technical specification defining standardized interception hooks, Policy Enforcement Points (PEPs), and Policy Decision Points (PDPs) within agent runtime environments [^evt-wg-security-and-privacy-file-046f0824f830-a24a7025]. It provides deterministic boundary controls to enforce runtime security policies, sandboxing, and execution mediation between models, tools, and underlying host infrastructure.

# Architecture / Specification
The specification establishes an extensible interface model for agent harnesses:
- **Lifecycle Interception**: Hooks into agent planning, dispatch, tool invocation, and reflection phases to evaluate state changes before execution.
- **Policy Enforcement Points (PEP)**: Intermediaries intercepting outbound tool requests, data egress, or command executions to assert policy compliance prior to execution.
- **Policy Decision Points (PDP)**: Pluggable or external engines evaluating authorization, parameter constraints, and contextual security rules.

# Lifecycle History
The specification originated from technical presentations at the Unprompted conference in San Francisco and was submitted as a draft proposal (PR #45) within the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) [^evt-wg-security-and-privacy-file-046f0824f830-a24a7025]. As of November 2026, the specification is under evaluation for potential transfer or joint stewardship under a newly proposed Agent Harness working group aligned with runtime execution environments [^evt-wg-security-and-privacy-file-046f0824f830-a24a7025].

[^evt-wg-security-and-privacy-file-046f0824f830-a24a7025]: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/2026-11-16.md
