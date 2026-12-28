---
type: working-group
title: Agentic Commerce Working Group
description: Technical working group establishing protocol-neutral capability maps,
  interoperability guidance, and evidence requirements for autonomous and agent-assisted
  commercial transactions.
resource: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
tags:
- commerce
- working-group
- governance
- payments
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:26:47.180232+00:00'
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
The Agentic Commerce Working Group is an Agentic AI Foundation technical committee body focused on establishing vendor-neutral architectures, capability taxonomies, and interoperability standards for autonomous commercial transactions.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Co-chaired by Ilya Grigorik (Shopify) and Rahul Bansal (OpenAI), the group addresses both conversational commerce and autonomous machine transactions spanning payment execution, discovery, and disputes reconciliation.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]

# Architecture / Specification
The working group's foundational deliverable is the Agentic Commerce Capability Map, which decomposes commercial capabilities across payment delivery, trust, and discovery layers.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Recent evaluations incorporate the x402 payment protocol, an independent Linux Foundation effort abstracting single payment transactions across HTTP, Model Context Protocol (MCP), and Agent-to-Agent (A2A) transports using scheme, network, asset, and mechanism decompositions.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]

A primary architectural focus is post-transaction accountability and disputes reconciliation for delegated transactions where the cardholder is absent.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Because human behavioral signals (such as device telemetry or click trails) do not exist in delegated purchasing, the group explores structured replacements including verifiable-intent records, Know Your Agent ([../taxonomy/kya.md](../taxonomy/kya.md)) identity verification, and machine-readable consent surfaces for merchant terms.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]

# Lifecycle History
In August 2026, the group evaluated the x402 payment protocol rail alongside Payment Service Provider (PSP) dispute frameworks, establishing boundaries between intent enforcement at the agent harness layer and final settlement at the rail layer.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] Upcoming work streams include deep-dive evaluations of the Order Network eXchange (OnX) standard and the Machine Payment Protocol (MPP), as well as contributing candidate terms to the universal taxonomy.[^evt-wg-agentic-commerce-file-922f59c26329-125f7307] [^evt-ws-taxonomy-landscape-issue-14]

[^evt-wg-agentic-commerce-file-922f59c26329-125f7307]: https://github.com/aaif/wg-agentic-commerce/blob/ee7be8500b8aefa949f0b8f6d1606f2a1d5e0809/reporting/2026-08-report.md
[^evt-ws-taxonomy-landscape-issue-14]: https://github.com/aaif/ws-taxonomy-landscape/issues/14
