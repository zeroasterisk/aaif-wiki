---
type: standard
title: Agent Identity Primitives
description: Foundational specification defining agent identity attestation models,
  multi-type evidence structures, accountability primitives, and dynamic delegation
  requirements.
resource: https://github.com/aaif/wg-identity-and-trust/issues/26
tags:
- standards
- identity
- attestation
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:32:25.014196+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-26
  resource: https://github.com/aaif/wg-identity-and-trust/issues/26
  author: tejaduggaraju
  last_modified: '2026-11-12T00:46:14+00:00'
- id: evt-wg-identity-and-trust-issue-28
  resource: https://github.com/aaif/wg-identity-and-trust/issues/28
  author: tejaduggaraju
  last_modified: '2026-11-12T00:42:56+00:00'
---

# Overview
The Agent Identity Primitives specification defines foundational mechanisms for establishing, verifying, and revoking machine-verifiable identity for autonomous AI agents across organizational boundaries [^evt-wg-identity-and-trust-issue-26]. Developed by the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), the standard establishes minimum attestation requirements, cryptographic provenance proofs, and delegation models tailored to non-human autonomous workloads.

# Architecture / Specification
The specification addresses core requirements where conventional identity protocols (such as RFC 8693 token exchange and pull-based revocation) fail to accommodate agentic execution characteristics [^evt-wg-identity-and-trust-issue-28]:
- **Chain Length**: Agent workflows instantiate recursive subagents and peer invocations, resulting in delegation chains significantly deeper than traditional human-to-service flows [^evt-wg-identity-and-trust-issue-28].
- **Dynamic Paths**: Agent routing and tool selection occur dynamically during inference rather than static design-time configuration, precluding pre-execution inspection of access graphs [^evt-wg-identity-and-trust-issue-28].
- **Unsupervised Autonomy**: Absence of human mediation during execution shortens the critical remediation window between compromise detection and actual harm, rendering pull-based or issuer-local revocation insufficient [^evt-wg-identity-and-trust-issue-28].
- **Unpredictable Resource Access**: Dynamic agent reasoning means resource usage cannot be statically deduced from code inspection, requiring cryptographically verifiable provenance and delegated authority proofs [^evt-wg-identity-and-trust-issue-28].

## Attestation Typology
Section 3.4 distinguishes six complementary attestation classes [^evt-wg-identity-and-trust-issue-26]:
1. **Identity Attestation**: The foundational credential signed by a trusted authority proving identity to a relying party.
2. **Provenance Attestation**: Cryptographic proof establishing agent origin, training provenance, and authoring metadata.
3. **Software Attestation**: Measurement verifying that the running agent implementation matches declared reference binaries or code manifests.
4. **Environment / Hardware Attestation**: Platform measurements verifying genuine execution environments and secure enclaves.
5. **Approval Attestation**: Explicit records of human principal decisions authorizing a specific transaction or scope of action.
6. **Intervention Attestation**: Audit records documenting administrative interventions, policy modifications, or runtime configuration adjustments.

Under proposed issuance models, provenance, software, and environment attestations function as pre-issuance evidence evaluated by an issuer before minting an identity attestation [^evt-wg-identity-and-trust-issue-26].

[^evt-wg-identity-and-trust-issue-26]: https://github.com/aaif/wg-identity-and-trust/issues/26
[^evt-wg-identity-and-trust-issue-28]: https://github.com/aaif/wg-identity-and-trust/issues/28
