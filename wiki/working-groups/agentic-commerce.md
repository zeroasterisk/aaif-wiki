---
type: working-group
title: Agentic Commerce Working Group
description: Technical working group defining protocol-neutral interfaces across product
  discovery, checkout negotiation, headless payment, and fulfillment.
resource: https://github.com/aaif/wg-agentic-commerce/blob/3e7f24d4a4b6b9e75b2493887a04eb5156cacd00/reporting/2026-09-report.md
tags:
- governance
- working-group
- commerce
- payments
- fulfillment
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:55:34.301659+00:00'
sources:
- id: evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447
  resource: https://github.com/aaif/wg-agentic-commerce/blob/3e7f24d4a4b6b9e75b2493887a04eb5156cacd00/reporting/2026-09-report.md
  author: Ilya Grigorik
  last_modified: '2026-10-12T21:19:45-07:00'
- id: evt-wg-agentic-commerce-pr-9
  resource: https://github.com/aaif/wg-agentic-commerce/pull/9
  author: igrigorik
  last_modified: '2026-10-13T08:27:46+00:00'
---

# Overview
The Agentic Commerce Working Group is a technical working group within the Agentic AI Foundation co-chaired by Ilya Grigorik (Shopify) and Rahul Bansal (OpenAI).[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447] The group standardizes protocol-neutral capability maps, reference architectures, and gap analyses governing how autonomous AI agents discover goods, negotiate checkouts, execute headless payments, and coordinate post-purchase fulfillment.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]

# Architecture / Specification
The working group organizes its technical deliverables around three core commercial protocol layers:
- **Fulfillment and Operations**: Engaging with the Order Network eXchange (onX) stewarded by the Commerce Operations Foundation to map 14 MCP tools and 9 shared resources into back-office ERP, WMS, and 3PL systems.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]
- **Headless HTTP Payments**: Incorporating the Machine Payments Protocol (MPP) submitted to the IETF for native HTTP 402 challenge-based payments for API, inference, and service access.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]
- **Agent-to-Merchant Interaction**: Integrating Universal Commerce Protocol (UCP) specifications for structured disclosures, resumable prerequisite actions, and Web Bot Auth identity bindings.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]
- **Deliverables**: The working group maintains the [Agentic Commerce Capability Map](../resources/agentic-commerce-capability-map.md), an ongoing Gap Analysis, and upcoming Reference Architectures.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]

# Lifecycle History
- **September 2026**: Conducted technical deep dives across onX, MPP, and UCP (August 2026 edition), expanding the Capability Map to cover the full purchase lifecycle and launching cross-working-group alignments with Identity & Trust and Security & Privacy.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447][^evt-wg-agentic-commerce-pr-9]

# References
- [Agentic Commerce Capability Map](../resources/agentic-commerce-capability-map.md)
- [Agent-In-The-Loop Transaction](../taxonomy/agent-in-the-loop-transaction.md)
- [Agent-Initiated Transaction](../taxonomy/agent-initiated-transaction.md)
- [Delegated Payment](../taxonomy/delegated-payment.md)

[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]: https://github.com/aaif/wg-agentic-commerce/blob/3e7f24d4a4b6b9e75b2493887a04eb5156cacd00/reporting/2026-09-report.md
[^evt-wg-agentic-commerce-pr-9]: https://github.com/aaif/wg-agentic-commerce/pull/9
