---
type: resource
title: Working Group Chairs Toolkit
description: Modular Python utility and CLI orchestrating LFX MCP meeting queries,
  Zoom transcript downloads, and structured report synthesis.
resource: https://github.com/aaif/working-group-chairs/pull/3
tags:
- tooling
- lfx
- automation
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:46:51.373471+00:00'
sources:
- id: evt-working-group-chairs-pr-3
  resource: https://github.com/aaif/working-group-chairs/pull/3
  author: 91pavan
  last_modified: '2026-10-19T16:57:39+00:00'
- id: evt-wg-observability-and-traceability-file-7c02d5e673bb-b7cb2b21
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/f10288d27f769a4ff90184490100a0f7fdbc4d4e/meeting-minutes/2026-10-14.md
  author: Pavan Sudheendra
  last_modified: '2026-10-19T15:06:04+01:00'
---

# Overview
The Working Group Chairs Toolkit (`wg-toolkit`) is a modular Python utility and automation framework designed to streamline operational administration for AAIF working group chairs[^evt-working-group-chairs-pr-3]. The toolkit automates meeting recording ingest, transcript parsing, and reporting data extraction across Linux Foundation platform services[^evt-working-group-chairs-pr-3][^evt-wg-observability-and-traceability-file-7c02d5e673bb-b7cb2b21].

# Architecture / Specification
## Core Components
The toolkit packages modular operational components to support working group administrative pipelines[^evt-working-group-chairs-pr-3]:
- LFX MCP Client: Interfaces with the LFX Model Context Protocol server using OAuth via `mcp-remote` or direct bearer-token authentication, supporting tool discovery and response pagination[^evt-working-group-chairs-pr-3].
- Transcript Utilities: Parses WebVTT and plain-text transcripts, and automates Zoom transcript downloads with optional Playwright browser automation fallback[^evt-working-group-chairs-pr-3].
- Structured-Output Model Client: Integrates with OpenAI-compatible endpoints to generate structured completions adhering to defined JSON schemas for meeting minutes and reports[^evt-working-group-chairs-pr-3].
- Shared Operational Helpers: Enforces date and URL validation, non-overwriting atomic file output, and sanitized error messages preventing credential leakage[^evt-working-group-chairs-pr-3].

# Lifecycle History
The toolkit was proposed as a shared utility within the chairs repository to standardize LFX MCP interaction and automate transcript ingestion across foundation working groups[^evt-working-group-chairs-pr-3][^evt-wg-observability-and-traceability-file-7c02d5e673bb-b7cb2b21].

[^evt-wg-observability-and-traceability-file-7c02d5e673bb-b7cb2b21]: https://github.com/aaif/wg-observability-and-traceability/blob/f10288d27f769a4ff90184490100a0f7fdbc4d4e/meeting-minutes/2026-10-14.md
[^evt-working-group-chairs-pr-3]: https://github.com/aaif/working-group-chairs/pull/3
