---
type: guideline
title: Attestation Assurance Table
description: Guidance framework and worked-case matrix evaluating agent execution
  evidence across acting-side, observer-preserved, and timing boundaries into discrete
  verification outcomes.
resource: https://github.com/aaif/wg-attestation-and-evidence/pull/1
tags:
- guideline
- attestation
- evidence
- verification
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
The Attestation Assurance Table is a guidance framework developed by the [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md) to assess the evidentiary weight of agent attestations, action records, and third-party observations.[^evt-wg-attestation-and-evidence-pr-1] It structures verification without prescribing normative protocol specifications by evaluating replayable, pinned test vectors against three custody and observation tiers.[^evt-wg-attestation-and-evidence-pr-1][^evt-wg-attestation-and-evidence-pr-4]

# Architecture / Specification
The framework organizes verification vectors across three horizontal observation rows:
1. **Acting-Side-Only Records**: Claims emitted solely by the acting agent runtime without external witness confirmation.[^evt-wg-attestation-and-evidence-pr-1]
2. **Observer-Preserved Telemetry**: Attestations witnessed and recorded by independent intermediaries, gateways, or target systems.[^evt-wg-attestation-and-evidence-pr-1][^evt-wg-attestation-and-evidence-pr-2]
3. **Both-Sides Timing Boundaries**: Reconciled logs evaluating concurrent timestamps, deduplication keys, and sequencing between client and server.[^evt-wg-attestation-and-evidence-pr-2][^evt-wg-attestation-and-evidence-pr-4]

Each case evaluates inputs against minimally differing criteria to assign one of four standardized states: `ACCEPT`, `REJECT`, `AMBIGUOUS`, or `NOT_MEASURED`.[^evt-wg-attestation-and-evidence-pr-4]

The framework documents four practical operational domains:
- **Protocol Evidence**: Evaluated against the Agent Multi-party Evidence Protocol (AMEP) test suite.[^evt-wg-attestation-and-evidence-pr-1]
- **Payment Disputes**: Evaluating agent commerce receipts with stripped signature suites, on-chain settlement proofs, and deduplication keys.[^evt-wg-attestation-and-evidence-pr-2]
- **Coding-Agent Enforcement Outages**: Addressing local runs where approval services terminate mid-session, deny patterns trigger silent halts, or pre-execution hooks fail while the process exits cleanly.[^evt-wg-attestation-and-evidence-pr-4]
- **Reply Loss and Retries**: Establishing whether a fresh request ID constitutes a legitimate retry or an unintended second effect when write confirmations are lost, utilizing [Ambit](../resources/ambit.md) single-action receipts.[^evt-wg-attestation-and-evidence-pr-5]

# Lifecycle History
- **Initial Mapping**: Proposed via working group proposals and implemented with AMEP vectors in PR#1.[^evt-wg-attestation-and-evidence-pr-1]
- **Domain Expansion**: Expanded with commerce vectors (PR#2), coding-agent outages (PR#4), and reply-loss retry verification (PR#5).[^evt-wg-attestation-and-evidence-pr-2][^evt-wg-attestation-and-evidence-pr-4][^evt-wg-attestation-and-evidence-pr-5]

# References
- Working group: [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md)
- Taxonomy: [Three-State Reconciliation](../taxonomy/three-state-reconciliation.md), [Witness Scope](../taxonomy/witness-scope.md)
- Vector source: [Ambit](../resources/ambit.md)

[^evt-wg-attestation-and-evidence-pr-1]: https://github.com/aaif/wg-attestation-and-evidence/pull/1
[^evt-wg-attestation-and-evidence-pr-2]: https://github.com/aaif/wg-attestation-and-evidence/pull/2
[^evt-wg-attestation-and-evidence-pr-4]: https://github.com/aaif/wg-attestation-and-evidence/pull/4
[^evt-wg-attestation-and-evidence-pr-5]: https://github.com/aaif/wg-attestation-and-evidence/pull/5
