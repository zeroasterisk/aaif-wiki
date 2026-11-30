---
type: resource
title: Agentic Commerce Capability Map
description: Protocol-neutral reference framework defining commerce interfaces, payment
  delivery rails, discovery, price quotes, and evidence reconciliation.
resource: https://github.com/aaif/wg-agentic-commerce/pull/10
tags:
- resource
- commerce
- capability-map
- specifications
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:38:55.340813+00:00'
sources:
- id: evt-wg-agentic-commerce-pr-10
  resource: https://github.com/aaif/wg-agentic-commerce/pull/10
  author: evoleinik
  last_modified: '2026-11-24T15:21:04+00:00'
---

# Overview

The Agentic Commerce Capability Map is a protocol-neutral reference framework mapping functional capabilities, interfaces, and delivery rails across multi-stakeholder commercial transactions mediated by autonomous agents [^evt-wg-agentic-commerce-pr-10]. It evaluates existing protocols—including UCP, ACP, AP2, x402, Visa TAP, and Mastercard VI—against standard transaction requirements [^evt-wg-agentic-commerce-pr-10].

# Architecture / Specification

### Discovery and Negotiation Dimensions (DN1–DN6)
Deliverable 1 defines six core capability rows governing pre-purchase discovery, merchant disclosures, and agent commitments [^evt-wg-agentic-commerce-pr-10]:
1. **Fact Source (DN1)**: Verifiability and origin tracking for merchant product data [^evt-wg-agentic-commerce-pr-10].
2. **Fact Check (DN2)**: Validation mechanisms ensuring product specifications have not been spoofed or degraded [^evt-wg-agentic-commerce-pr-10].
3. **Fit Claims (DN3)**: Evaluation of merchant claims against buyer intent and operational constraints [^evt-wg-agentic-commerce-pr-10].
4. **Price Disclosure (DN4)**: Transparent, complete disclosure of item pricing, taxes, and secondary fees before contract creation [^evt-wg-agentic-commerce-pr-10].
5. **Quote and Acceptance (DN5)**: Structured negotiation, binding quote emission, and cryptographic or signed acceptance of checkout terms [^evt-wg-agentic-commerce-pr-10].
6. **Record of Presentation (DN6)**: Verifiable, non-repudiable audit record of exactly what data, terms, and quotes were presented to and evaluated by the agent [^evt-wg-agentic-commerce-pr-10].

### Protocol Scoring and Gap Analysis
Capabilities are evaluated using structured rubrics verified through blind multi-reviewer scoring to establish protocol coverage, missing capabilities, and gap analysis feeding into Deliverable 2 [^evt-wg-agentic-commerce-pr-10].

# Lifecycle History

Established under the Agentic Commerce Working Group charter. Discovery and negotiation capabilities (DN1–DN6) were introduced via PR #10 as input for Deliverable 1 [^evt-wg-agentic-commerce-pr-10].

[^evt-wg-agentic-commerce-pr-10]: https://github.com/aaif/wg-agentic-commerce/pull/10
