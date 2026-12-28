---
type: resource
title: Context Advisory Exchange
description: Open protocol and envelope specification enabling agents to request and
  verify bounded, governed context sub-graphs over MCP and A2A transports.
resource: https://github.com/aaif/project-proposals/issues/83
tags:
- protocol
- context
- governance
- mcp
- a2a
- proposal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:24:29.572830+00:00'
sources:
- id: evt-project-proposals-issue-83
  resource: https://github.com/aaif/project-proposals/issues/83
  author: dwolfson
  last_modified: '2026-12-18T01:37:00+00:00'
---

# Overview
The Context Advisory Exchange (CAX) is a proposed open protocol for governed enterprise context designed to deliver auditable, structured domain knowledge to agents in place of uninspected, vendor-specific payloads.[^evt-project-proposals-issue-83] Submitted as an AAIF Sandbox proposal under the [Project Proposal Process](../policies/project-proposal-process.md), CAX defines how an agent queries a context provider using an anchor concept and receives a bounded sub-graph enclosed in a verifiable metadata envelope.[^evt-project-proposals-issue-83]

# Architecture / Specification
CAX functions as an application-level data payload format and exchange pattern layered atop existing transport protocols rather than introducing new network layers.[^evt-project-proposals-issue-83]

## Request and Response Semantics
A consumer submits a query containing:[^evt-project-proposals-issue-83]
- **Anchor**: The target business concept, metric, dataset, policy, or glossary term.[^evt-project-proposals-issue-83]
- **Question & Intent**: Free text or standardized question references accompanied by an explicit operational intent.[^evt-project-proposals-issue-83]
- **Scope**: Explicit filters constraining geographic jurisdiction, temporal bounds, organizational unit, or regulatory regime.[^evt-project-proposals-issue-83]

The provider returns a bounded sub-graph of entities and typed relationships wrapped in a governance envelope detailing:[^evt-project-proposals-issue-83]
- `compiledFor`: The authenticated caller identity extracted strictly from transport session authentication rather than user-supplied payload tokens.[^evt-project-proposals-issue-83]
- `disclosure`: Granular reporting of which elements were included or withheld and their policy rationale.[^evt-project-proposals-issue-83]
- `requestHandling`: Traceability indicating how each request hint was evaluated.[^evt-project-proposals-issue-83]
- `asOfTime` & Replay Fingerprint: Point-in-time timestamping, computational budget constraints, and canonical content fingerprints enabling deterministic replay validation and compliance audit.[^evt-project-proposals-issue-83]

## Protocol Bindings and Schemas
- **Model Context Protocol (MCP)**: Primary binding where a CAX provider serves as an MCP server providing `cax_get_context_subgraph` and `cax_continue_subgraph` tools, along with `cax://capabilities` and `cax://vocabulary` resources.[^evt-project-proposals-issue-83]
- **Agent2Agent (A2A)**: Secondary binding advertising CAX via Agent Card extensions containing provider capability documents.[^evt-project-proposals-issue-83]
- **Profiles**: Carries established external standards as validated profiles, including Apache Ossie metrics, Open Data Contract Standard (ODCS), and OpenLineage events.[^evt-project-proposals-issue-83]

# Lifecycle History
- **2025–2026**: Developed within the Context Intelligence Workgroup (CIWG) under LF AI & Data, producing 12 core requirements and 10 architectural decisions.[^evt-project-proposals-issue-83]
- **December 2026**: Renamed from Context Exchange Protocol (CXP) to Context Advisory Exchange (CAX) following trademark reviews, and released reference implementation v0.2.0.[^evt-project-proposals-issue-83]
- **Intake**: Submitted to the AAIF Technical Committee for Sandbox onboarding under the [Project Lifecycle Policy](../policies/project-lifecycle-policy.md).[^evt-project-proposals-issue-83]

# References
- Project Proposal: https://github.com/aaif/project-proposals/issues/83 [^evt-project-proposals-issue-83]
- Reference Specification: https://github.com/odpi/context-advisory-exchange [^evt-project-proposals-issue-83]

[^evt-project-proposals-issue-83]: https://github.com/aaif/project-proposals/issues/83
