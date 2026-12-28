---
type: working-group
title: Attestation and Evidence Working Group
description: Technical working group establishing open guidance, schemas, and verification
  practices for tamper-evident agent execution records and attestation assurance.
resource: https://github.com/aaif/wg-attestation-and-evidence/issues/10
tags:
- working-group
- governance
- attestation
- evidence
- assurance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:29:52.809978+00:00'
sources:
- id: evt-wg-attestation-and-evidence-issue-10
  resource: https://github.com/aaif/wg-attestation-and-evidence/issues/10
  author: giskard09
  last_modified: '2026-12-28T16:14:19+00:00'
---

# Overview

The Attestation and Evidence Working Group is an Agentic AI Foundation technical body developing vendor-neutral frameworks, data schemas, and verification methodologies to record, sign, and audit agent interactions. The group's primary mandate is establishing rigorous criteria for tamper-evident [action records](../taxonomy/action-record.md) that prove what an autonomous agent executed, in what environment, and under what authorization [^evt-wg-attestation-and-evidence-issue-10].

The working group defines objective evaluation criteria to differentiate cryptographic proof of data integrity from claims of operational correctness, preventing misleading assurance guarantees in autonomous systems [^evt-wg-attestation-and-evidence-issue-10].

# Architecture / Specification

The working group coordinates technical deliverables across several workstreams:

- **[Attestation Assurance Table](../guidelines/attestation-assurance-table.md)**: A structured framework mapping evidence strength across observer custody boundaries, temporal anchoring, and verification persistence lifecycles [^evt-wg-attestation-and-evidence-issue-10].
- **[Evidence Record Specification](../standards/evidence-record-spec.md)**: Interoperable schemas defining signed envelope structures, witness attestations, and execution trace bindings.
- **[Evidence Strength Labels](../taxonomy/evidence-strength-labels.md)**: Standardized appraisal taxonomy categorizing claims by observation source, custody boundary, and witness independence.
- **Temporal and Cryptographic Anchoring**: Defining operational requirements for cryptographic timestamps, detailing the trust limits of rollup sequencer clocks, base-layer consensus timestamps, and ephemeral data availability windows [^evt-wg-attestation-and-evidence-issue-10].

# Lifecycle History

- **Issue #10**: Deliberated worked examples for the assurance table exploring clock provenance (rollup sequencer vs base-layer consensus) and data retention expiration in on-chain anchors [^evt-wg-attestation-and-evidence-issue-10].

# References

- [Attestation Assurance Table](../guidelines/attestation-assurance-table.md)
- [Evidence Record Specification](../standards/evidence-record-spec.md)
- [Witness Scope](../taxonomy/witness-scope.md)

[^evt-wg-attestation-and-evidence-issue-10]: https://github.com/aaif/wg-attestation-and-evidence/issues/10
