---
type: guideline
title: Attestation Assurance Table
description: Framework evaluating agent execution evidence strength across witness
  custody, assertion source, clock attribution, and verification retention limits.
resource: https://github.com/aaif/wg-attestation-and-evidence/issues/10
tags:
- attestation
- evidence
- verification
- assurance
- temporal-anchoring
- blockchain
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

The Attestation Assurance Table is an evaluation framework maintained by the [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md) to assess the evidentiary strength and tamper-resistance of agent execution records. It establishes standardized appraisal dimensions—including witness custody, assertion provenance, temporal boundaries, and persistence lifecycles—to verify what an agent did and under what trust assumptions that evidence can be independently audited.

Rather than treating digital signatures or hashes as binary proof of correctness, the assurance table evaluates the structural boundaries and trust dependencies of each evidence claim, differentiating self-attested telemetry from third-party witnessed traces [^evt-wg-attestation-and-evidence-issue-10].

# Architecture / Specification

The assurance table organizes evaluation criteria across several primary verification axes:

- **Custody and Witnessing**: Classifying observation records by their observer boundary, aligning with [witness scope](../taxonomy/witness-scope.md) and [evidence strength labels](../taxonomy/evidence-strength-labels.md).
- **Assertion Provenance**: Determining whether claims are self-reported by the agent harness or corroborated by independent network, gateway, or hardware infrastructure [^evt-wg-attestation-and-evidence-issue-10].
- **Temporal Anchoring ("When")**: Determining the authority and clock source that establishes an [action record](../taxonomy/action-record.md)'s latest timestamp [^evt-wg-attestation-and-evidence-issue-10].
- **Retention and Availability ("For How Long")**: Identifying data retention windows, consensus prune cycles, and external archive dependencies required to independently re-verify cryptographic proofs over time [^evt-wg-attestation-and-evidence-issue-10].

## Clock Attribution and Anchor Boundaries

Worked examples under evaluation illustrate that anchoring a digest to a distributed ledger or rollup proves existence prior to a timestamp, but the reliability of that timestamp depends directly on clock governance [^evt-wg-attestation-and-evidence-issue-10]:

1. **Sequencer-Clock Anchoring**: In Layer 2 rollups, initial block timestamps are asserted by the sequencer's clock [^evt-wg-attestation-and-evidence-issue-10]. Permissible drift parameters may allow the sequencer clock to operate significantly behind (e.g., up to 24 hours) or ahead (e.g., ~13 minutes) of Layer 1 consensus, meaning a compromised or lagging sequencer can cause records to appear older than they are [^evt-wg-attestation-and-evidence-issue-10].
2. **Consensus-Clock Batching**: When batch data is posted to a base layer, the block time is governed by consensus validators, but node timestamps reflect when a block was due rather than strict wall-clock publication [^evt-wg-attestation-and-evidence-issue-10].
3. **Data Availability Pruning**: On-chain data availability layers may enforce finite retention windows (such as ~18-day pruning cycles for blob transactions), requiring verifiers to rely on persistent archive copies checked against on-chain root hashes for post-window auditability [^evt-wg-attestation-and-evidence-issue-10].
4. **Non-Truth of Anchored Content**: Cryptographic timestamps establish a latest time bound for the existence of specific bytes but provide zero assurance regarding the truthfulness or correctness of the agent's reported actions [^evt-wg-attestation-and-evidence-issue-10].

# Lifecycle History

- **Issue #10 Discussion**: Introduced worked examples analyzing clock attribution, rollup sequencer drift, and data availability expiry for the "when" and "for how long" columns of the table [^evt-wg-attestation-and-evidence-issue-10].

# References

- [Evidence Record Specification](../standards/evidence-record-spec.md)
- [Evidence Strength Labels](../taxonomy/evidence-strength-labels.md)
- [Witness Scope](../taxonomy/witness-scope.md)

[^evt-wg-attestation-and-evidence-issue-10]: https://github.com/aaif/wg-attestation-and-evidence/issues/10
