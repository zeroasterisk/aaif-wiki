---
type: working-group
title: Identity and Trust Working Group
description: Technical working group standardizing vendor-neutral specifications,
  attestation models, delegation chains, and multi-party payment dispute evidence.
resource: https://github.com/aaif/wg-identity-and-trust/issues/33
tags:
- identity
- trust
- attestation
- working-group
- dispute-evidence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:02:50.133121+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-33
  resource: https://github.com/aaif/wg-identity-and-trust/issues/33
  author: astrogilda
  last_modified: '2026-12-01T08:15:29+00:00'
---

# Overview
The Identity and Trust Working Group develops vendor-neutral specifications, attestation frameworks, and trust architectures for autonomous AI agents. Its work establishes standards for agent identity verification, credential delegation chains, cryptographic intent mandates, and verifiable dispute records across multi-party execution boundaries[^evt-wg-identity-and-trust-issue-33].

# Scope and Deliverables
The working group collaborates closely with the [Agentic Commerce Working Group](../working-groups/agentic-commerce.md), the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), and the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) to define standard interchange structures for agent identity, authorization, and accountability[^evt-wg-identity-and-trust-issue-33].

## Payment Dispute Evidence Standardization
Autonomous transactions introduce novel failure modes where cryptographic signatures and payment authorizations remain technically valid, but the executed transaction deviates semantically from the user's intent mandate—such as purchasing an unintended product variant within authorized price thresholds[^evt-wg-identity-and-trust-issue-33]. To resolve disputes without relying solely on proprietary merchant or acquirer assertions, the working group explores standardized evidence join schemas modeled after Certificate Transparency principles[^evt-wg-identity-and-trust-issue-33].

Under this proposal, resolving disputed agent-initiated purchases requires reconciling four distinct [action records](../taxonomy/action-record.md) held across independent parties[^evt-wg-identity-and-trust-issue-33]:
1. **Agent Platform Instruction**: The authenticated user prompt, context, and intent mandate defining authorized purchase bounds[^evt-wg-identity-and-trust-issue-33].
2. **Gateway Scope Check**: The policy enforcement check recorded by the agent harness or proxy runtime at execution time[^evt-wg-identity-and-trust-issue-33].
3. **Issuer Authentication Record**: The financial authentication result and credential attestation emitted by the card issuer or payment network[^evt-wg-identity-and-trust-issue-33].
4. **Merchant Fulfillment Record**: The merchant's signed order and delivery confirmation detailing the exact goods or services rendered[^evt-wg-identity-and-trust-issue-33].

Test suites validating these multi-party mandate chains—including offline verification of scope failures, unauthorized merchants, and semantic mismatches—are developed against open conformance harnesses such as `agent-evidence-verify` and `agent-evidence-vectors`[^evt-wg-identity-and-trust-issue-33].

# References
[^evt-wg-identity-and-trust-issue-33]: Proposal for a shared format for agent payment dispute evidence and four-record join reconciliation (aaif/wg-identity-and-trust#33).
