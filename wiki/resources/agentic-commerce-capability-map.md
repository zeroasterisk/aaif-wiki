---
type: resource
title: Agentic Commerce Capability Map
description: Protocol-neutral reference framework defining functional capabilities,
  payment rail decompositions, and lifecycle checkpoints across commercial agent interactions.
resource: https://github.com/aaif/wg-agentic-commerce/pull/13
tags:
- commerce
- capability-map
- specifications
- booked-services
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:07:01.089064+00:00'
sources:
- id: evt-wg-agentic-commerce-pr-13
  resource: https://github.com/aaif/wg-agentic-commerce/pull/13
  author: smcd
  last_modified: '2026-12-13T22:38:03+00:00'
- id: evt-wg-agentic-commerce-pr-14
  resource: https://github.com/aaif/wg-agentic-commerce/pull/14
  author: saschawitaseck
  last_modified: '2026-12-10T12:43:56+00:00'
---

# Overview

The Agentic Commerce Capability Map is a protocol-neutral reference framework maintained by the [../working-groups/agentic-commerce.md](../working-groups/agentic-commerce.md) Working Group [^evt-wg-agentic-commerce-pr-14]. It decomposes end-to-end commercial workflows into granular capabilities, mapping requirements across candidate protocols including UCP, ACP, AP2, and vertical-specific standards.

# Architecture / Specification

### Booked Services Lifecycle (S1–S6)
A dedicated capability matrix maps service bookings where resource holds precede final payment and can undergo post-purchase alteration [^evt-wg-agentic-commerce-pr-14]:
- **S1 (Hold)**: Reservation of a resource prior to transaction commitment.
- **S2 (Deposit and Balance)**: Segmented payment allocation with deferred balance settlement.
- **S3 (Withdrawal Instant)**: The exact temporal boundary defining statutory or contractual withdrawal rights.
- **S4 (Reschedule)**: Post-checkout modification of delivery timeframes.
- **S5 (No-Show Terms)**: Default and penalty enforcement criteria.
- **S6 (Earliest Finality)**: Calculation of the non-reversible sale instant, governing expiration parameters across preceding workflow stages.

Protocol coverage across S1–S6 is evaluated against UCP, ACP, AP2, and Wix's Universal Scheduling Protocol (USP) [^evt-wg-agentic-commerce-pr-14].

### Buyer Capacity and Distance Sale Verification (BC1–BC4)
Commerce flows involving age-restricted or jurisdiction-regulated goods introduce explicit buyer capacity capability rows [^evt-wg-agentic-commerce-pr-13]:
- **BC1**: Distance sales eligibility validation into the specified delivery destination.
- **BC3**: Timing and venue of verification (pre-order checkpoint versus delivery handoff).
- **BC4**: Contract capacity verification ensuring autonomous agents operate within delegated consumer legal thresholds.

# Lifecycle History

- **2026-12-18**: Proposed capability extensions for booked services (PR#14) and buyer legal capacity checks (PR#13) submitted for Deliverable 1 intake [^evt-wg-agentic-commerce-pr-13] [^evt-wg-agentic-commerce-pr-14].

[^evt-wg-agentic-commerce-pr-13]: https://github.com/aaif/wg-agentic-commerce/pull/13
[^evt-wg-agentic-commerce-pr-14]: https://github.com/aaif/wg-agentic-commerce/pull/14
