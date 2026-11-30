---
type: working-group
title: Agentic Commerce Working Group
description: Technical working group defining protocol-neutral interfaces, capability
  models, payment delivery rails, and dispute evidence for autonomous commercial transactions.
resource: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
tags:
- commerce
- working-group
- payments
- disputes
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:52:22.989076+00:00'
sources:
- id: evt-wg-agentic-commerce-file-922f59c26329-125f7307
  resource: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
  author: Ilya Grigorik
  last_modified: '2026-09-01T19:33:08-07:00'
- id: evt-ws-taxonomy-landscape-issue-14
  resource: https://github.com/aaif/ws-taxonomy-landscape/issues/14
  author: malbasic
  last_modified: '2026-09-02T21:33:31+00:00'
---

# Overview
The Agentic Commerce Working Group is an AAIF technical body chartered to define protocol-neutral architectural interfaces, payment models, and trust signal propagation standards for autonomous AI transactions [^evt-wg-agentic-commerce-file-922f59c26329-125f7307]. Co-chaired by representatives from Shopify and OpenAI, the group addresses end-to-end transaction flows where agents execute purchases on behalf of principals [^evt-wg-agentic-commerce-file-922f59c26329-125f7307].

# Focus Areas and Workstreams
The working group pursues several core technical streams:
- **Capability Map**: A unified taxonomy and architectural reference decomposing payment scheme, network, asset, and mechanism layers, supporting cart checkouts and context micropayments [^evt-wg-agentic-commerce-file-922f59c26329-125f7307].
- **Payment Rail Integrations**: Technical integration of payment protocols including x402, Order Network eXchange (OnX), and Machine Payment Protocol (MPP) across HTTP, MCP, and A2A transports [^evt-wg-agentic-commerce-file-922f59c26329-125f7307].
- **Dispute and Evidence Reconstruction**: Protocols for post-transaction accountability when cardholders are absent, establishing standards for verifiable-intent records, Know Your Agent (KYA) provenance, and merchant policy consent surfaces [^evt-wg-agentic-commerce-file-922f59c26329-125f7307].
- **Taxonomy Harmonization**: Contributing candidate terms and disambiguators in coordination with the [Taxonomy and Landscape Working Group](../working-groups/taxonomy-and-landscape.md) [^evt-ws-taxonomy-landscape-issue-14].

# Lifecycle History
In August 2026, the working group conducted deep dives on x402 payment rail delivery and post-transaction dispute evidence [^evt-wg-agentic-commerce-file-922f59c26329-125f7307]. Terminology submissions to the Foundation taxonomy were also queued [^evt-ws-taxonomy-landscape-issue-14].

[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
[^evt-ws-taxonomy-landscape-issue-14]: https://github.com/aaif/ws-taxonomy-landscape/issues/14
