---
type: working-group
title: Attestation and Evidence Working Group
description: Technical working group developing guidance to make agent attestations,
  tool verifications, and execution evidence independently auditable without normative
  specification constraints.
resource: https://github.com/aaif/wg-attestation-and-evidence/pull/1
tags:
- governance
- working-group
- attestation
- evidence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:23:59.035055+00:00'
sources:
- id: evt-wg-attestation-and-evidence-pr-1
  resource: https://github.com/aaif/wg-attestation-and-evidence/pull/1
  author: DSHCorrectover
  last_modified: '2026-12-21T06:33:24+00:00'
- id: evt-wg-attestation-and-evidence-pr-2
  resource: https://github.com/aaif/wg-attestation-and-evidence/pull/2
  author: holistis
  last_modified: '2026-12-21T12:30:08+00:00'
- id: evt-wg-attestation-and-evidence-pr-4
  resource: https://github.com/aaif/wg-attestation-and-evidence/pull/4
  author: duolaAmengweb3
  last_modified: '2026-12-20T04:49:10+00:00'
- id: evt-wg-attestation-and-evidence-pr-5
  resource: https://github.com/aaif/wg-attestation-and-evidence/pull/5
  author: jw-ond
  last_modified: '2026-12-20T14:32:58+00:00'
---

# Overview
The Attestation and Evidence Working Group is an Agentic AI Foundation technical body chartered to establish practical guidance, replayable evaluation vectors, and evidence-reconciliation frameworks for autonomous agent systems.[^evt-wg-attestation-and-evidence-pr-1] Operating under a strict "guidance, not specifications" boundary, the group evaluates cross-verification methodologies rather than defining new cryptographic formats or transport protocols.[^evt-wg-attestation-and-evidence-pr-1]

The working group's primary deliverable is an assurance-table matrix assessing evidence strength across three distinct observation tiers: acting-side-only records, observer-preserved telemetry, and both-sides timing boundaries.[^evt-wg-attestation-and-evidence-pr-1][^evt-wg-attestation-and-evidence-pr-2]

# Architecture / Specification
The working group maps evidence claims onto four discrete evaluation outcomes: `ACCEPT`, `REJECT`, `AMBIGUOUS`, and `NOT_MEASURED`.[^evt-wg-attestation-and-evidence-pr-4] Guidance is demonstrated across four core worked-case domains:
- **Agent Multi-party Evidence Protocol (AMEP)**: Mapping pinned test vectors from Correctover suites onto assurance rows to evaluate multi-party attestation.[^evt-wg-attestation-and-evidence-pr-1]
- **Payment and Commerce Disputes**: Evaluating agentic commerce receipts concerning stripped signature families, on-chain settlement verification, and transaction deduplication keys.[^evt-wg-attestation-and-evidence-pr-2]
- **Local Coding-Agent Enforcement Outages**: Evaluating failure modes where local approval services halt mid-session, deny patterns block file modifications, or untrusted hooks fail while the host CLI still exits `0`.[^evt-wg-attestation-and-evidence-pr-4]
- **Retries After Reply Loss**: Disambiguating legitimate retries from unintended duplicate business writes when network replies are lost, using single-action receipt vectors from [Ambit](../resources/ambit.md).[^evt-wg-attestation-and-evidence-pr-5]

These cases directly ground [Three-State Reconciliation](../taxonomy/three-state-reconciliation.md) and [Witness Scope](../taxonomy/witness-scope.md) taxonomy primitives in reproducible offline test suites.

# Lifecycle History
- **PR#1**: Added initial worked cases mapping AMEP pinned vectors to assurance-table rows.[^evt-wg-attestation-and-evidence-pr-1]
- **PR#2**: Added worked cases for agentic commerce and payment dispute receipts.[^evt-wg-attestation-and-evidence-pr-2]
- **PR#4**: Added nine sanitized, replayable vectors covering local coding-agent enforcement outages.[^evt-wg-attestation-and-evidence-pr-4]
- **PR#5**: Added worked guidance and Ambit verification vectors resolving retries following reply loss on business writes.[^evt-wg-attestation-and-evidence-pr-5]

# References
- Operational guidance: [Attestation Assurance Table](../guidelines/attestation-assurance-table.md)
- Evidence verification: [Ambit](../resources/ambit.md)

[^evt-wg-attestation-and-evidence-pr-1]: https://github.com/aaif/wg-attestation-and-evidence/pull/1
[^evt-wg-attestation-and-evidence-pr-2]: https://github.com/aaif/wg-attestation-and-evidence/pull/2
[^evt-wg-attestation-and-evidence-pr-4]: https://github.com/aaif/wg-attestation-and-evidence/pull/4
[^evt-wg-attestation-and-evidence-pr-5]: https://github.com/aaif/wg-attestation-and-evidence/pull/5
