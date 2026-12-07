---
type: working-group
title: Agentic Commerce Working Group
description: AAIF technical working group establishing protocol-neutral capability
  models, lifecycle architectures, and transaction boundaries across agentic commerce.
resource: https://github.com/aaif/wg-agentic-commerce/blob/3e7f24d4a4b6b9e75b2493887a04eb5156cacd00/reporting/2026-09-report.md
tags:
- working-group
- commerce
- payments
- onx
- mpp
- ucp
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:22:14.171909+00:00'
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
The Agentic Commerce Working Group is a technical working group within the Agentic AI Foundation focused on developing protocol-neutral capability models, lifecycle architectures, and boundary specifications for agent-mediated transactions.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447] Chaired by representatives from Shopify and OpenAI, the group evaluates emerging specifications and integration architectures spanning the full commercial lifecycle from discovery and checkout to headless payments and back-office fulfillment.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]

# Architecture / Specification
The working group analyzes agentic commerce across three complementary architectural layers:[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]
- **Agent-to-Business Layer:** Exemplified by the Universal Commerce Protocol (UCP), addressing discovery, cart, checkout, and order capture between agents and merchants, including resumable actions (such as out-of-band 3-D Secure challenges), structured disclosure obligations, and federated identity integration.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]
- **Headless Payment Step:** Exemplified by the Machine Payments Protocol (MPP), framing payment as an HTTP primitive using HTTP 402 challenge-response mechanisms for metered sessions, data retrieval, and inference without human form interaction.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]
- **Fulfillment and Operations Layer:** Exemplified by the Order Network eXchange (onX) stewarded by the Commerce Operations Foundation, standardizing post-order capture state, inventory promises, shipment, and returns across order management, warehouse, and ERP systems using Model Context Protocol tools and shared resources.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]

Key technical deliverables include the [Agentic Commerce Capability Map](../resources/agentic-commerce-capability-map.md) and an accompanying Gap Analysis cataloging open challenges in consent attestation, cross-boundary authorization, and asynchronous merchant interactions.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]

# Lifecycle History
The group conducted deep dives into onX, MPP, and the UCP August 2026 edition in September 2026, achieving full end-to-end coverage across the commercial transaction lifecycle and preparing the first unified Capability Map draft.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447] Planned collaborations include joint initiatives with the [Identity & Trust Working Group](identity-and-trust.md) and [Security & Privacy Working Group](security-and-privacy.md) regarding agent authentication and authority delegation in commercial transactions.[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]

[^evt-wg-agentic-commerce-file-60f28464dd94-cf7d9447]: https://github.com/aaif/wg-agentic-commerce/blob/3e7f24d4a4b6b9e75b2493887a04eb5156cacd00/reporting/2026-09-report.md
