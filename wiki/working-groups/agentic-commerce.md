---
type: working-group
title: Agentic Commerce Working Group
description: AAIF technical working group establishing open, protocol-neutral capability
  maps, interoperability standards, and governance patterns for commercial AI agent
  transactions.
resource: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
tags:
- commerce
- payments
- working-group
- disputes
- x402
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:06:35.016381+00:00'
sources:
- id: evt-wg-agentic-commerce-file-922f59c26329-125f7307
  resource: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
  author: Ilya Grigorik
  last_modified: '2026-09-01T19:33:08-07:00'
---

# Overview
The Agentic Commerce Working Group establishes vendor-neutral capability models, integration patterns, and operational boundaries for AI agents executing commercial transactions on behalf of human principals.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Chaired by representatives from Shopify and OpenAI, the group addresses end-to-end purchasing flows spanning conversational shopping sessions, autonomous micropayments, and dispute adjudication.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]

# Architecture / Specification
The group's workstream focuses on protocol-neutral commerce primitives and post-purchase accountability:[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]

- **Capability Mapping and Payment Rails**: Mapping commercial capabilities across HTTP, MCP, and A2A transports, integrating protocol primitives such as x402—an abstracted single-transaction payment specification structured across scheme, network, asset, and mechanism layers.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]
- **Dispute and Evidence Architecture**: Reconstructing authorization, identity, and intent when the cardholder is absent during delegated agent execution.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] In delegated agent flows, conventional click trails and device fingerprinting are superseded by verifiable-intent records, Know Your Agent (KYA) identity credentials, and explicit consent surface capture.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]
- **Autonomous and Micropayment Flows**: Accommodating machine-driven access fees, pay-per-use context retrieval, and single-unit digital commerce alongside traditional cart-shaped shopping checkouts.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]

# Lifecycle History
In August 2026, the working group reviewed payment delivery using the Linux Foundation's x402 specification, identifying boundaries where policy enforcement and intent verification remain within the agent layer.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Concurrently, the group initiated post-transaction accountability research with payment service providers (PSPs), setting upcoming reviews for the Order Network eXchange (OnX) standard and Machine Payment Protocol (MPP).[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Related work connects to the [Agentic Commerce Capability Map](../resources/agentic-commerce-capability-map.md) and [Delegated Authority Conformance Cases](../resources/delegated-authority-conformance-cases.md).

[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
