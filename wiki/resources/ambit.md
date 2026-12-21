---
type: resource
title: Ambit
description: Open action-receipt specification and offline verification framework
  binding pre-action decisions to tamper-evident execution records and retry validation.
resource: https://github.com/aaif/wg-attestation-and-evidence/pull/5
tags:
- resource
- verification
- receipts
- attestation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:23:59.035055+00:00'
sources:
- id: evt-wg-attestation-and-evidence-pr-5
  resource: https://github.com/aaif/wg-attestation-and-evidence/pull/5
  author: jw-ond
  last_modified: '2026-12-20T14:32:58+00:00'
---

# Overview
Ambit is an open-source verification profile and action-receipt specification designed to generate and evaluate cryptographic evidence for single-action agent operations.[^evt-wg-attestation-and-evidence-pr-5] It binds pre-action authorization and intent to post-execution records, allowing independent verifiers to validate tool executions offline.[^evt-wg-attestation-and-evidence-pr-5]

# Architecture / Specification
Ambit provides single-action receipt verification by coupling tamper-evident signature envelopes with explicit execution metadata. Its offline verification suite evaluates action receipts against expected control criteria without requiring live access to the acting agent runtime.[^evt-wg-attestation-and-evidence-pr-5]

Within the [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md), synthetic vectors from Ambit are utilized to resolve reply-loss ambiguity in commercial transactions.[^evt-wg-attestation-and-evidence-pr-5] These vectors model scenarios where an agent loses the response to a financial write (such as a refund) and attempts a retry, allowing offline evaluation of whether target ledger entries, registration holds, or independent readbacks admit a second attempt or reject it as a duplicate.[^evt-wg-attestation-and-evidence-pr-5]

# Lifecycle History
- **PR#5 Integration**: Synthetic Ambit vectors and offline verification scripts adopted as worked examples for reply-loss retry verification in WG Attestation and Evidence.[^evt-wg-attestation-and-evidence-pr-5]

# References
- Guidance: [Attestation Assurance Table](../guidelines/attestation-assurance-table.md)
- Working group: [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md)

[^evt-wg-attestation-and-evidence-pr-5]: https://github.com/aaif/wg-attestation-and-evidence/pull/5
