---
type: standard
title: Agent Identity Primitives
description: Foundational specification defining agent identity attestation models,
  multi-type evidence structures, delegation chains, and revocation mechanics across
  autonomous systems.
resource: https://github.com/aaif/wg-identity-and-trust/issues/27
tags:
- identity
- trust
- attestation
- delegation
- revocation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:37:40.536607+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-27
  resource: https://github.com/aaif/wg-identity-and-trust/issues/27
  author: tejaduggaraju
  last_modified: '2026-11-12T00:36:49+00:00'
---

# Overview
The Agent Identity Primitives specification establishes a vendor-neutral identity and trust model for autonomous agents, defining attestation claims, delegation chains, and revocation mechanics [^evt-wg-identity-and-trust-issue-27]. Developed under the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), the standard defines how agents represent capability boundaries and accountable principals to relying parties [^evt-wg-identity-and-trust-issue-27].

# Architecture / Specification

## Accountability and Revocation Model
The identity model links agents to accountable entities through verifiable delegation chains:
- **Revocation Triggers:** Revocation of an agent's mandate or identity may be triggered by the principal, the designated responsible party, an upstream accountable party, or the underlying runtime provider [^evt-wg-identity-and-trust-issue-27].
- **Root Authority Trust Withdrawal:** An identified challenge under working group review concerns the mechanism for withdrawing trust when an ultimate accountable party or root authority is determined untrustworthy by an external regulatory or legal finding [^evt-wg-identity-and-trust-issue-27].
- **Cross-Domain Propagation Gaps:** Existing delegation protocols lack standardized broadcast mechanisms to push revocation notifications out of band to external relying parties that have previously verified and cached agent credentials [^evt-wg-identity-and-trust-issue-27].

# Lifecycle History
- **Draft v0.1**: Initial specification draft defining accountability (Section 3.2), revocability (Section 3.6), and interoperability gaps (Section 4) [^evt-wg-identity-and-trust-issue-27].
- **Issue #27**: Opened discussion on third-party standing for root trust withdrawal and out-of-band revocation propagation to relying parties [^evt-wg-identity-and-trust-issue-27].

# References
- [Identity and Trust Working Group](../working-groups/identity-and-trust.md)
- [Delegated Authority Conformance Cases](../resources/delegated-authority-conformance-cases.md)

[^evt-wg-identity-and-trust-issue-27]: https://github.com/aaif/wg-identity-and-trust/issues/27
