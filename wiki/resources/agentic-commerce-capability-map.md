---
type: resource
title: Agentic Commerce Capability Map
description: Protocol-neutral reference framework defining commerce lifecycle capabilities,
  cross-boundary evidence records, and principal verification requirements.
resource: https://github.com/aaif/wg-agentic-commerce/pull/12
tags:
- commerce
- capabilities
- verification
- standards
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:48:24.499329+00:00'
sources:
- id: evt-wg-agentic-commerce-pr-12
  resource: https://github.com/aaif/wg-agentic-commerce/pull/12
  author: MarcMolas
  last_modified: '2026-12-07T07:55:10+00:00'
---

# Overview
The Agentic Commerce Capability Map provides a protocol-neutral reference framework defining operational capabilities, state transitions, and verification requirements across agent-mediated commercial transactions.[^evt-wg-agentic-commerce-pr-12] Under development by the [Agentic Commerce Working Group](../working-groups/agentic-commerce.md), the deliverable establishes baseline requirements for principal identification, transaction scoping, and bilateral verification logging between autonomous agents and merchants.[^evt-wg-agentic-commerce-pr-12]

# Architecture / Specification
The capability framework defines structured lifecycle rows spanning agent discovery, negotiation, and checkout execution, incorporating proposed principal verification requirements (C1–C6):[^evt-wg-agentic-commerce-pr-12]

- **C1: Principal Verification as Checkout Step**: Formal verification that the acting agent is authorized by a verified [principal](../taxonomy/principal.md) prior to transaction commitment.[^evt-wg-agentic-commerce-pr-12]
- **C2: Request Binding**: Cryptographic or contextual binding of verification assertions to a single, specific checkout request to prevent replay attacks across merchant sessions.[^evt-wg-agentic-commerce-pr-12]
- **C3: Scope and Limit Enforcement**: Evaluation of transaction parameters against explicit operational thresholds and [mandate](../taxonomy/mandate.md) limits defined for the agent.[^evt-wg-agentic-commerce-pr-12]
- **C4: Revocation Bounds**: Authority validation incorporating verifiable revocation mechanisms with a declared upper time bound.[^evt-wg-agentic-commerce-pr-12]
- **C5: Merchant Record of Check**: Retention requirements specifying how merchants store non-repudiable evidence of the authority check, including minimum record retention floors.[^evt-wg-agentic-commerce-pr-12]
- **C6: Agent Record of Destination Check**: Reciprocal verification logging where the agent records proof of verifying merchant endpoint identity and checkout terms before releasing transaction state.[^evt-wg-agentic-commerce-pr-12]

### Bilateral Evidence and Gaps
Rows C5 and C6 interface with cross-cutting [evidence records](../standards/evidence-record-spec.md) to ensure mutual accountability without requiring proprietary platform dependencies.[^evt-wg-agentic-commerce-pr-12] The framework also identifies candidate gaps in current specifications regarding destination checks that cryptographic attestations leave open at execution time.[^evt-wg-agentic-commerce-pr-12]

# Lifecycle History
- Proposed as participant input for Deliverable 1 (Capability Map) and Gap Analysis in `aaif/wg-agentic-commerce` PR #12, addressing tracking issue #5.[^evt-wg-agentic-commerce-pr-12]

# References
- [WG Agentic Commerce PR #12](https://github.com/aaif/wg-agentic-commerce/pull/12)

[^evt-wg-agentic-commerce-pr-12]: https://github.com/aaif/wg-agentic-commerce/pull/12
