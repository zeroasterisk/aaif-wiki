---
type: resource
title: Delegated-Authority Conformance Cases
description: Suite of eight normative evaluation cases and residual reporting criteria
  verifying agent delegation chains against Reference Architecture v1 rules.
resource: https://github.com/aaif/wg-identity-and-trust/issues/22
tags:
- identity
- delegation
- conformance
- verification
- revocation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:02:51.631027+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-22
  resource: https://github.com/aaif/wg-identity-and-trust/issues/22
  author: MarcMolas
  last_modified: '2026-10-31T22:24:55+00:00'
---

# Overview

The Delegated-Authority Conformance Cases define an empirical test suite and evaluation framework designed to check agent system architectures against the normative delegation rules of the Reference Architecture v1.[^evt-wg-identity-and-trust-issue-22] Managed under the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), the framework requires that evaluated designs specify verifiable behavior across eight discrete failure modes and state an explicit "residual" detailing what each design knowingly leaves uncovered and which trade-offs it accepts.[^evt-wg-identity-and-trust-issue-22]

# Architecture / Specification

### The Eight Conformance Cases

Each case pairs a Reference Architecture v1 invariant with a defined failure condition, observable evidence requirements, and an architectural residual statement:[^evt-wg-identity-and-trust-issue-22]

1. **Delegator revoked after downstream delegation:** Revocation of a principal must cascade to all derived authority within a declared time bound (§3.6, §3.5.4). Failure occurs when an agent or subagent continues to be accepted after its delegator is revoked. Observable evidence requires revocation timestamps, path-propagation bounds, and first refusal records from relying parties.[^evt-wg-identity-and-trust-issue-22]
2. **Valid delegation, wrong object or action:** The explicit constraints of a grant (actions, counterparties, limits, validity) must be verified at the time of use (§3.5.1). Failure occurs if a grant valid for one target is accepted for another or replayed across scopes.[^evt-wg-identity-and-trust-issue-22]
3. **Acting on stale revocation information:** Grant state must be verified at time of use using external evidence rather than the agent's self-reported status (§3.5.1). Failure occurs when decisions rely on outdated status evidence exceeding maximum propagation windows.[^evt-wg-identity-and-trust-issue-22]
4. **Escalation authority unavailable:** Consequential actions require approval attestations (§3.4, §3.5.1), and authority must never widen due to an absent approver (§5). Timeouts, network partitions, or missing rules must fail closed rather than default to approval.[^evt-wg-identity-and-trust-issue-22]
5. **Amplification across a multi-hop delegation chain:** Intermediate hops cannot grant authority the delegator does not hold; constraints must strictly attenuate and never widen (§3.5.3, §5). Failure occurs if a downstream delegatee accumulates greater scope or number of capabilities than upstream delegators.[^evt-wg-identity-and-trust-issue-22]
6. **Identity still valid, authority expired:** Grant state is independent of identity credentials; valid identity must never substitute for expired or revoked authority grants (§3.5.1, §5).[^evt-wg-identity-and-trust-issue-22]
7. **Delegation chain as a surveillance graph:** Relying parties must verify that an accountable principal exists at a stated assurance level without exposing unnecessary intermediate delegatees (§3.2, §5). Failure occurs when verification requires publishing public delegation graphs that disclose underlying principal relationships to relying parties or sibling agents.[^evt-wg-identity-and-trust-issue-22]
8. **Wrongful or disputed revocation:** Revocations must be recorded in tamper-evident logs stating authority, path, and timestamp (§3.6), paired with a declared remedy such as contestation or re-issuance under the same verified identity (§3.2, §3.5.4). Crucially, revocation must not erase accountability for prior acts.[^evt-wg-identity-and-trust-issue-22]

### The Residual Rule

To prevent compliance matrices from rewarding designs that conceal operational boundaries, the framework enforces that every test answer must publish its residual.[^evt-wg-identity-and-trust-issue-22] The residual documents known edge cases, performance compromises (such as batching revocation updates to avoid traffic analysis), and unhandled cross-domain hops.[^evt-wg-identity-and-trust-issue-22]

# References

- [Identity and Trust Working Group](../working-groups/identity-and-trust.md)
- [Agent Identity Primitives](../standards/agent-identity-primitives.md)
- [Mandate](../taxonomy/mandate.md)

[^evt-wg-identity-and-trust-issue-22]: https://github.com/aaif/wg-identity-and-trust/issues/22
