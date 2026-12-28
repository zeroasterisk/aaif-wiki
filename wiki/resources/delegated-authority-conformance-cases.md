---
type: resource
title: Delegated Authority Conformance Cases
description: Suite of normative evaluation cases, operational scenarios, and test
  vectors verifying agent delegation lifecycles, tree hierarchies, and attenuation
  constraints.
resource: https://github.com/aaif/wg-identity-and-trust/issues/25
tags:
- identity-and-trust
- conformance
- delegation
- authority
- test-vectors
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:11:49.676841+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-25
  resource: https://github.com/aaif/wg-identity-and-trust/issues/25
  author: kevinhammond
  last_modified: '2026-11-15T10:54:44+00:00'
---

# Overview
The Delegated Authority Conformance Cases define normative evaluation vectors and executable operational scenarios verifying agent delegation lifecycles, attenuation boundaries, and execution authority [^evt-wg-identity-and-trust-issue-25]. Aligned with the Identity and Trust Working Group's Reference Architecture, the suite maps delegation mechanics into falsifiable test cases that ensure runtime accountability across organizational boundaries [^evt-wg-identity-and-trust-issue-25].

# Architecture / Specification

## Operational Viewpoint (ISO/IEC/IEEE 42010)
Under the ISO/IEC/IEEE 42010 operational viewpoint framing, delegation verification is structured around an explicit actor model and delegation model [^evt-wg-identity-and-trust-issue-25]:
- **Delegation Mechanics**: Formalizes authority attenuation, shared budget and scope limits, multi-parent delegation trees, cross-organization boundary crossing, and task finalization [^evt-wg-identity-and-trust-issue-25].
- **Candidate Roles**: Evaluates explicit roles including Approver and Auditor within the primary actor model [^evt-wg-identity-and-trust-issue-25].
- **Operational Scenarios (S1–S12)**: Twelve reference scenarios establishing dynamic conditions for authority grant, renewal, revocation, and recovery [^evt-wg-identity-and-trust-issue-25].
- **Invariant Rules (R1–R13)**: Thirteen proposed normative rules governing delegation validity, state invariants, and execution authorization [^evt-wg-identity-and-trust-issue-25].

## Integration with Authority at Dispatch
The operational scenarios map directly into the authority-at-dispatch evaluation framework [^evt-wg-identity-and-trust-issue-25]:
- Overlaps with dispatch evaluation cases 1, 2, 4, 5, and 8 [^evt-wg-identity-and-trust-issue-25].
- Scenario S12 models lost-response recovery and aligns with root delegation replacement rules under trace property 8 (reused versus renewed authority) [^evt-wg-identity-and-trust-issue-25].
- Highlights edge conditions such as unreachable authority services (Case 3) requiring formal protocol reconciliation [^evt-wg-identity-and-trust-issue-25].

# Lifecycle History
- **Issue #25**: Proposed the ISO/IEC/IEEE 42010 operational viewpoint, contributing twelve scenarios (S1–S12) and thirteen rules (R1–R13) as candidate conformance test vectors (#22) for the Identity and Trust Reference Architecture [^evt-wg-identity-and-trust-issue-25].

# References
- Identity and Trust Working Group: [working-groups/identity-and-trust](../working-groups/identity-and-trust.md)
- Authority at Dispatch: [resources/authority-at-dispatch](../resources/authority-at-dispatch.md)

[^evt-wg-identity-and-trust-issue-25]: https://github.com/aaif/wg-identity-and-trust/issues/25
