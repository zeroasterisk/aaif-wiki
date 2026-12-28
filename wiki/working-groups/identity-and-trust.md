---
type: working-group
title: Identity and Trust Working Group
description: Technical working group establishing vendor-neutral standards, attestation
  models, delegation chains, and verifiable records for agent identity.
resource: https://github.com/aaif/wg-identity-and-trust/pull/31
tags:
- identity
- trust
- attestation
- working-groups
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:16:58.340231+00:00'
sources:
- id: evt-wg-identity-and-trust-pr-31
  resource: https://github.com/aaif/wg-identity-and-trust/pull/31
  author: wlad232
  last_modified: '2026-11-30T04:50:02+00:00'
- id: evt-wg-identity-and-trust-issue-32
  resource: https://github.com/aaif/wg-identity-and-trust/issues/32
  author: wlad232
  last_modified: '2026-11-30T04:50:05+00:00'
- id: evt-wg-identity-and-trust-issue-33
  resource: https://github.com/aaif/wg-identity-and-trust/issues/33
  author: astrogilda
  last_modified: '2026-12-01T08:15:29+00:00'
---

# Overview
The Identity and Trust Working Group is an AAIF technical body focused on vendor-neutral standards, delegation structures, and cryptographic attestation models governing autonomous agent identities and mandates.

# Architecture / Specification
The group standardizes protocols and evidence schemas that establish verifiable trust across heterogeneous agent deployments.

## Round 2 Conformance Records
The working group is developing standardized, checkable machine-readable record schemas (`case-record.schema.json`) along with dependency-free validators to record conformance across common evaluation cases[^evt-wg-identity-and-trust-pr-31][^evt-wg-identity-and-trust-issue-32]. These schemas capture execution start events, status versions, declared bounds, refusal reasons, in-flight policies, and evidence digests, mapped against reference baselines[^evt-wg-identity-and-trust-pr-31][^evt-wg-identity-and-trust-issue-32].

## Agent Payment Dispute Evidence
Discussions in the working group address shared formats for agent payment dispute evidence in commercial transactions[^evt-wg-identity-and-trust-issue-33]. Proposals evaluate reconciling four distinct operational records—agent platform instructions, gateway policy checks, card issuer/network authorizations, and merchant delivery receipts—to allow independent verification when cryptographic validation succeeds but transaction intent is disputed[^evt-wg-identity-and-trust-issue-33].

# Lifecycle History
Proposed agendas and governance issues introduced formal maintenance roles for Round 2 record schemas[^evt-wg-identity-and-trust-pr-31][^evt-wg-identity-and-trust-issue-32], while commercial dispute evidence formats were submitted for cross-group consideration with [Observability and Traceability](../working-groups/observability-and-traceability.md)[^evt-wg-identity-and-trust-issue-33].

# References
- [Agentic Commerce Working Group](../working-groups/agentic-commerce.md)
- [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md)

[^evt-wg-identity-and-trust-issue-32]: https://github.com/aaif/wg-identity-and-trust/issues/32
[^evt-wg-identity-and-trust-issue-33]: https://github.com/aaif/wg-identity-and-trust/issues/33
[^evt-wg-identity-and-trust-pr-31]: https://github.com/aaif/wg-identity-and-trust/pull/31
