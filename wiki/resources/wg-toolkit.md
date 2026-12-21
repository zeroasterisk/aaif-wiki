---
type: resource
title: WG Toolkit
description: Reusable Python library and CLI automation framework interfacing with
  Linux Foundation LFX MCP endpoints, meeting transcripts, and LLM structured outputs.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/2f69c870d5f6d8ede852e5c956fe96127a247414/scripts/wg-toolkit/README.md
tags:
- automation
- tooling
- python
- lfx
- mcp
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:22:28.855363+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-537f2936247b-4790b483
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/2f69c870d5f6d8ede852e5c956fe96127a247414/scripts/wg-toolkit/README.md
  author: Pavan Sudheendra
  last_modified: '2026-12-17T08:57:20+00:00'
- id: evt-wg-observability-and-traceability-file-1eabacd88449-ec388b3e
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/2f69c870d5f6d8ede852e5c956fe96127a247414/scripts/meeting-minutes/README.md
  author: Pavan Sudheendra
  last_modified: '2026-12-17T08:57:20+00:00'
---

# Overview
The WG Toolkit (`wg-toolkit`) is a reusable Python library and execution framework developed within the AAIF [../working-groups/observability-and-traceability.md](Observability & Traceability Working Group) to automate governance workflows, meeting minutes generation, and reporting over Linux Foundation (LFX) data surfaces [^evt-wg-observability-and-traceability-file-537f2936247b-4790b483]. The toolkit abstracts LFX Model Context Protocol (MCP) authentication, transcript extraction, and strict JSON Schema completions, providing a shared automation foundation across all AAIF working groups [^evt-wg-observability-and-traceability-file-1eabacd88449-ec388b3e].

# Architecture / Specification
The toolkit is organized into four core functional modules [^evt-wg-observability-and-traceability-file-537f2936247b-4790b483]:
- `wg_toolkit.lfx`: Provides `LfxConfig` and `LfxClient` managing LFID OAuth through an `mcp-remote` bridge helper or direct bearer tokens (`LFX_MCP_TOKEN`), dynamic tool lookups, and `collect_pages` pagination over LFX meeting endpoints.
- `wg_toolkit.transcripts`: Implements `Cue` parsing for WebVTT and plain-text transcripts and `TranscriptDownloader`, providing direct Zoom VTT retrieval alongside headless Playwright Chromium fallbacks.
- `wg_toolkit.llm`: Exposes `ModelConfig` and `StructuredModelClient` executing strict JSON Schema completions against OpenAI-compatible APIs while checking transport errors, model refusals, and token truncations.
- `wg_toolkit.common`: Standardizes ISO date validation, HTTPS verification, credential-safe error logging, and immutable, owner-only JSON output generation.

Security controls within `LfxConfig.from_env` withhold sensitive credentials such as `LFX_MCP_TOKEN` and `OPENAI_API_KEY` from child helper processes [^evt-wg-observability-and-traceability-file-537f2936247b-4790b483].

[^evt-wg-observability-and-traceability-file-1eabacd88449-ec388b3e]: https://github.com/aaif/wg-observability-and-traceability/blob/2f69c870d5f6d8ede852e5c956fe96127a247414/scripts/meeting-minutes/README.md
[^evt-wg-observability-and-traceability-file-537f2936247b-4790b483]: https://github.com/aaif/wg-observability-and-traceability/blob/2f69c870d5f6d8ede852e5c956fe96127a247414/scripts/wg-toolkit/README.md
