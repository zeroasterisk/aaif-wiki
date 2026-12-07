---
type: resource
title: Delegated Authority Conformance Cases
description: Evaluation framework and test cases verifying agent delegation chains,
  cascading revocation bounds, and authority-at-dispatch validation.
resource: https://github.com/aaif/wg-identity-and-trust/issues/25
tags:
- identity
- delegation
- conformance
- authority
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:39:26.630881+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-25
  resource: https://github.com/aaif/wg-identity-and-trust/issues/25
  author: kevinhammond
  last_modified: '2026-11-15T10:54:44+00:00'
---

# Overview
The Delegated Authority Conformance Cases define an evaluation framework and testable verification suite for agent delegation chains, authority attenuation, and runtime revocation within the [Identity and Trust Working Group](../working-groups/identity-and-trust.md)[^evt-wg-identity-and-trust-issue-25]. The suite evaluates how authority, accountability, and limits propagate across multi-agent execution graphs, providing candidate test cases for the Identity Reference Architecture[^evt-wg-identity-and-trust-issue-25].

# Architecture / Specification
The suite aligns with the draft ISO/IEC/IEEE 42010 operational viewpoint for agent identity, translating operational delegation rules into checked properties and behavioral test cases[^evt-wg-identity-and-trust-issue-25]:

- **Delegation Invariants**: Verifies core delegation mechanics, including authority attenuation, shared invocation limits, multi-parent delegation structures, cross-organizational boundary crossing, and mandate finalisation[^evt-wg-identity-and-trust-issue-25].
- **Candidate Scenarios (S1–S12)**: Structured behavioral sequences modeling agent interactions, authority propagation, and failure states, proposed as candidate conformance cases for the Reference Architecture appendix[^evt-wg-identity-and-trust-issue-25].
- **Authority-at-Dispatch Alignment**: Maps operational scenarios against dispatch failure modes, specifically covering valid authority assertion, lost responses (S12), and authority unreachability across distributed agents[^evt-wg-identity-and-trust-issue-25].
- **Operational Rules (R1–R13)**: Formal constraints governing role assignments (such as proposed approver and auditor roles), renewed versus reused root authority, and delegation tree invalidation[^evt-wg-identity-and-trust-issue-25].

# Lifecycle History
- Proposed candidate operational viewpoint scenarios (S1–S12) and rules (R1–R13) under ISO/IEC/IEEE 42010 to serve as executable conformance test cases in wg-identity-and-trust Issue #25[^evt-wg-identity-and-trust-issue-25].

[^evt-wg-identity-and-trust-issue-25]: https://github.com/aaif/wg-identity-and-trust/issues/25
