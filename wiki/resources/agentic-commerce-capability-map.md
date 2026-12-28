---
type: resource
title: Agentic Commerce Capability Map
description: Protocol-neutral reference framework mapping commercial capabilities,
  repeat request handling, and error semantics across agent protocols.
resource: https://github.com/aaif/wg-agentic-commerce/pull/17
tags:
- commerce
- interoperability
- specifications
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:29:20.586196+00:00'
sources:
- id: evt-wg-agentic-commerce-pr-17
  resource: https://github.com/aaif/wg-agentic-commerce/pull/17
  author: ogasurfproject-jpg
  last_modified: '2026-12-28T13:58:02+00:00'
---

# Overview
The Agentic Commerce Capability Map is a protocol-neutral reference framework mapping functional capabilities, transaction lifecycles, and boundary invariants across emerging agentic commerce protocols[^evt-wg-agentic-commerce-pr-17]. It evaluates multi-protocol interoperability across specifications including UCP, ACP, AP2, x402, and MPP.

# Architecture / Specification
A core operational section of the capability map analyzes repeated requests, idempotency, and recovery behaviors following lost responses[^evt-wg-agentic-commerce-pr-17].

## Repeat Request and Retention Dimensions (R1–R5)
The capability matrix maps five distinct protocol capabilities:
1. **Named Repeats (R1)**: Capabilities for answering duplicate requests explicitly by original transaction name or identifier[^evt-wg-agentic-commerce-pr-17].
2. **Request Identity Definition (R2)**: Standardized attributes determining whether an incoming payload is considered identical to a prior attempt[^evt-wg-agentic-commerce-pr-17].
3. **Retention Duration (R3)**: Declared duration an answering endpoint retains idempotency records; currently identified as an industry-wide gap as protocols lack mechanisms for stores to declare retention windows[^evt-wg-agentic-commerce-pr-17].
4. **Unknown Outcome Handling (R4)**: Explicit protocol rules defining when an agent may safely retransmit an order versus when it must pause and seek human escalation[^evt-wg-agentic-commerce-pr-17].
5. **Verifiable Refusal (R5)**: Provision of demonstrable refusal records that an agent can verify and surface after rejection[^evt-wg-agentic-commerce-pr-17].

## Divergent Conflict Semantics
Protocol analysis highlights semantic inconsistencies in standard HTTP responses: HTTP `409 Conflict` during repeated requests carries contradictory instructions across protocols, where some interpret it as a directive to retry with updated state while others treat it as a terminal refusal[^evt-wg-agentic-commerce-pr-17].

# Lifecycle History
- **2026-12**: Technical inputs introduced comparative rows R1 through R5 covering repeated order behavior and identified missing retention signaling across UCP, ACP, AP2, x402, and MPP[^evt-wg-agentic-commerce-pr-17].

[^evt-wg-agentic-commerce-pr-17]: https://github.com/aaif/wg-agentic-commerce/pull/17
