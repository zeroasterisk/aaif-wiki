---
type: standard
title: Agent Identity Primitives
description: Specification and reference architecture defining agent identity attestation
  models, evidence layers, cryptographic delegation chains, and principal resolution
  boundaries.
resource: https://github.com/aaif/wg-identity-and-trust/issues/36
tags:
- identity
- trust
- attestation
- delegation
- cryptography
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:21:06.927653+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-36
  resource: https://github.com/aaif/wg-identity-and-trust/issues/36
  author: MarcMolas
  last_modified: '2026-12-10T19:24:58+00:00'
---

# Overview

The Agent Identity Primitives specification establishes the technical architecture and cryptographic requirements for verifying AI agents, their underlying execution harnesses, and their delegation authority from human or corporate [principals](../taxonomy/principal.md). Developed within the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), this standard defines how agents produce verifiable identity claims, negotiate mutual trust across organizational boundaries, and substantiate authority without leaking unnecessary principal data.

The framework decouples runtime agent authentication from long-lived credentials, leveraging hardware-bound attestations, ephemeral delegation tokens, and verifiable credentials to support cross-domain agent interactions.

# Architecture / Specification

## Identity and Delegation Model

The architecture defines three primary layers:
1. **Root Principal Attestation**: Cryptographic anchoring of the human or legal entity assuming accountability for the agent's actions.
2. **Agent Instance and Harness Identity**: Hardware-rooted keys (e.g., vTPM/TEE) and runtime measurements verifying that the agent software executes within an untampered environment.
3. **Delegation Chains and Scope Mandates**: Bounded tokens signed by the principal defining operational authority, spending caps, tool access permissions, and validity windows.

## Proposed Governance and Unlinkability Enhancements

Active working-group proposals introduce refined constraints regarding principal privacy and revocation lifecycles [^evt-wg-identity-and-trust-issue-36]:

### Principal Resolution Isolation
Where a relying party verifies that a valid principal exists without learning their real-world identity, resolution back to the underlying person or organization is restricted exclusively to the root authority that verified the principal (or an entity designated in its published resolution policy). Each resolution attempt must be audited with the requestor's identity and legal grounds.

### Verification Lapse and Delegation Cascades
When a root authority withdraws a principal's verification or when that verification lapses (such as an enterprise identity provider disabling an offboarded employee), all downstream authority delegated across that principal's agent and subagent hierarchy must terminate within a declared time bound. Because existing delegation credentials retain valid cryptographic signatures, relying parties must independently validate the principal's standing at the time of invocation. To prevent tracking, this standing check must allow validation without transmitting identifying principal tokens back to the root authority.

### Cross-Relying-Party Unlinkability
Selective disclosure alone is insufficient to prevent correlation if multiple relying parties receive common pseudonyms, status index offsets, or credential signatures. When presenting claims to relying parties across separate trust domains, credentials must avoid sharing common identifiers, salts, keys, or status indices beyond the public parameters and identity of the root authority itself.

# Lifecycle History

- **2026-11**: Working draft forwarded to Technical Committee for architectural review.
- **2026-12**: Active proposals submitted addressing principal resolution privacy, delegation revocation cascading, and cross-party correlation resistance.

# References

- [AAIF Identity and Trust Working Group](../working-groups/identity-and-trust.md)
- [Principal Taxonomy Term](../taxonomy/principal.md)
- [Evidence Record Specification](../standards/evidence-record-spec.md)

[^evt-wg-identity-and-trust-issue-36]: https://github.com/aaif/wg-identity-and-trust/issues/36
