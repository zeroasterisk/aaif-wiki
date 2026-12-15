---
type: resource
title: Ambit
description: Open action-receipt specification and offline verification framework
  binding pre-action decisions to tool execution outcomes across connected paths.
resource: https://github.com/aaif/project-proposals/issues/81
tags:
- action-receipt
- auditability
- verification
- sandbox
- tool-paths
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:07:49.453547+00:00'
sources:
- id: evt-project-proposals-issue-81
  resource: https://github.com/aaif/project-proposals/issues/81
  author: jw-ond
  last_modified: '2026-12-14T14:46:04+00:00'
---

# Overview

Ambit is an open action-receipt project originating at Ond that defines tamper-evident receipts for actions executed across connected tool paths.[^evt-project-proposals-issue-81] The framework explicitly binds pre-action authorization decisions (such as allow, deny, or route for approval) to the exact action payload considered, distinguishing dispatch evidence from observed outcome evidence.[^evt-project-proposals-issue-81]

Proposed for the AAIF Sandbox stage, Ambit addresses verifiable agent execution by providing reproducible synthetic test vectors and an offline reference verifier that allows runtime environments, gateways, and relying parties to independently validate receipts against their own trust policies without runtime network calls.[^evt-project-proposals-issue-81]

# Architecture / Specification

Ambit structures action verification around deterministic receipts and modular offline checking:[^evt-project-proposals-issue-81]

- **Pre-Action Binding**: Associates an explicit policy evaluation decision with the prospective tool invocation before dispatch, adhering to the core tenets of the [proposal-execution split](../patterns/proposal-execution-split.md).[^evt-project-proposals-issue-81]
- **Dispatch vs. Outcome Partitioning**: Distinguishes between verifiable evidence that a tool invocation was dispatched and evidence confirming its terminal outcome, allowing unknown or indeterminate outcomes to be represented explicitly rather than assumed successful.[^evt-project-proposals-issue-81]
- **Offline Verifier**: Uses independent trust roots to evaluate [action-record](../taxonomy/action-record.md) validity, comparing dispatch parameters against approval baselines and matching output digests against cryptographic assertions.[^evt-project-proposals-issue-81]
- **Ecosystem Interoperability**: Explores standard integration points across the agent ecosystem, including associating receipts with Model Context Protocol tool calls, carrying receipt references in A2A task artifacts, and logging mediated decisions via [agentgateway](../resources/agentgateway.md).[^evt-project-proposals-issue-81]

# Lifecycle History

- **Project Proposal**: Submitted to the AAIF Technical Committee for Sandbox entry, targeting migration of the specification, synthetic vectors, and standalone TypeScript/Node.js verification SDK to a dedicated foundation repository under Apache-2.0 licensing.[^evt-project-proposals-issue-81]

# References

- [Action-Effect-Spec Repository](https://github.com/OndCo/Action-Effect-Spec)[^evt-project-proposals-issue-81]
- [Ambit Project Proposal](https://github.com/aaif/project-proposals/issues/81)[^evt-project-proposals-issue-81]

[^evt-project-proposals-issue-81]: https://github.com/aaif/project-proposals/issues/81
