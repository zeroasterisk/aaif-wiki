---
type: standard
title: Agent Identity Primitives
description: Specification defining agent identity attestation models, evidence layers,
  and delegation chain semantics rooted in verifiable principals.
resource: https://github.com/aaif/wg-identity-and-trust/issues/36
tags:
- identity
- primitives
- delegation
- principal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:07:01.089064+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-36
  resource: https://github.com/aaif/wg-identity-and-trust/issues/36
  author: MarcMolas
  last_modified: '2026-12-10T19:24:58+00:00'
---

# Overview

The Agent Identity Primitives specification establishes cryptographic standards, attestation frameworks, and lifecycle bounds linking autonomous agents to accountable principals [^evt-wg-identity-and-trust-issue-36]. Developed by the [../working-groups/identity-and-trust.md](../working-groups/identity-and-trust.md) Working Group, it specifies how agents claim, delegate, verify, and revoke authority without leaking confidential identity markers.

# Architecture / Specification

### Principal Identity Resolution
When relying parties verify that an authorized [../taxonomy/principal.md](../taxonomy/principal.md) exists without learning the principal's explicit identity, resolution is restricted to the issuing root authority or its designated resolution surrogate [^evt-wg-identity-and-trust-issue-36]. All identity resolution requests must follow a published process and create an auditable record documenting the requester and legal basis.

### Verification Lapse and Cascade Revocation
Delegation trust chains mandate strict cascade requirements upon root verification invalidation [^evt-wg-identity-and-trust-issue-36]:
- **Lapse Propagation**: If a root authority revokes verification of a principal or verification lapses, all downstream authority granted across the agent delegation tree must terminate within a declared temporal bound.
- **Blinded Verification**: Relying parties must be capable of verifying principal standing at execution time without sending identifiers that disclose to the root authority which relying party is auditing which principal.

### Cross-Domain Unlinkability
Selective disclosure mechanisms must prevent collusion across distinct relying parties [^evt-wg-identity-and-trust-issue-36]. Agent presentations presented across different trust domains cannot share common identifiers, public signature components, cryptographic salts, keys, or status indices derived from the principal, sharing only the root authority identity and public system parameters.

# Lifecycle History

- **2026-11-05**: Initial baseline stabilized on working branches prior to Technical Committee review.
- **2026-12-18**: Issue #36 introduced architectural refinements on principal resolution privacy, withdrawal cascade bounds, and anti-correlation constraints across relying parties [^evt-wg-identity-and-trust-issue-36].

[^evt-wg-identity-and-trust-issue-36]: https://github.com/aaif/wg-identity-and-trust/issues/36
