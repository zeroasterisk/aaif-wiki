---
type: resource
title: Agentic Commerce Capability Map
description: Protocol-neutral reference framework mapping functional capabilities
  across product discovery, exclusive pre-checkout holds, checkout negotiation, and
  allocation evidence.
resource: https://github.com/aaif/wg-agentic-commerce/issues/15
tags:
- commerce
- capability-map
- checkout
- protocols
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:20:34.446909+00:00'
sources:
- id: evt-wg-agentic-commerce-issue-15
  resource: https://github.com/aaif/wg-agentic-commerce/issues/15
  author: Anaciber
  last_modified: '2026-12-15T18:56:53+00:00'
---

# Overview
The Agentic Commerce Capability Map is a protocol-neutral reference matrix developed by the `../working-groups/agentic-commerce.md` to catalog functional requirements and structural gaps across agentic transactions. It spans the commercial lifecycle from intent elicitation and product discovery to pre-checkout resource reservation, `../taxonomy/agentic-checkout.md`, `../taxonomy/delegated-payment.md`, and post-purchase reconciliation.[^evt-wg-agentic-commerce-issue-15]

# Architecture / Specification
The capability map identifies functional capabilities, lifecycle phases, representative artifacts, and open protocol design questions across multi-agent commercial workflows.

## Pre-Checkout Allocation and Exclusivity Gap
Working group analysis highlights an architectural gap between product discovery and checkout execution where resources (e.g., seats, tables, appointments, or inventory) require temporary, exclusive reservation.[^evt-wg-agentic-commerce-issue-15] Existing protocols such as Universal Commerce Protocol (UCP), Universal Shopping Protocol (USP), and Model Context Protocol (MCP) lack fault-tolerant hold primitives that guarantee exclusivity across agent retries and gateway failover.

| Capability | Phase | Description | Representative Signals / Artifacts | Open Questions |
|---|---|---|---|---|
| Exclusive Hold | Between discovery and checkout | Temporary reservation of a single resource for an operation, guaranteeing no concurrent holds across retries, restarts, or failover events. | Monotonically unique operation ID, hold TTL, epoch counter, and log sequence position. | Responsibility allocation during instance failover; baseline platform assumptions following acknowledged holds. |
| Evidence of Allocation | All post-hold phases | Ordered, tamper-evident records enabling buyers, sellers, or third parties to audit which state transition committed the resource. | Signed state transitions (prior state, final state, epoch, position) signed by the answering business. | Federation with post-purchase `../taxonomy/action-record.md` structures. |

## Integration with Agentic Workflows
Exclusive holds prevent concurrent subagent race conditions during parallel search and booking workflows. By requiring verifiable state-transition proofs prior to executing payment calls, platforms can guarantee resource availability without risking double-allocation.

# References
- Working Group: `../working-groups/agentic-commerce.md`
- Related Taxonomy: `../taxonomy/agentic-checkout.md` and `../taxonomy/delegated-payment.md`
- WG Issue Discussion: Input for Deliverable 1 Capability Map [^evt-wg-agentic-commerce-issue-15]

[^evt-wg-agentic-commerce-issue-15]: https://github.com/aaif/wg-agentic-commerce/issues/15
