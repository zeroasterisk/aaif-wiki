---
type: resource
title: WG Toolkit
description: Modular Python utility library and CLI automating LFX MCP meeting queries,
  Zoom transcript downloads, and structured LLM summarization for AAIF working groups.
resource: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/scripts/wg-toolkit/README.md
tags:
- tooling
- automation
- lfx
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:41:29.534942+00:00'
sources:
- id: evt-working-group-chairs-file-537f2936247b-4efa392f
  resource: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/scripts/wg-toolkit/README.md
  author: Pavan Sudheendra
  last_modified: '2026-11-18T18:00:48+00:00'
- id: evt-working-group-chairs-file-b33563055168-489b9d89
  resource: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/README.md
  author: Pavan Sudheendra
  last_modified: '2026-11-18T18:00:48+00:00'
---

# Overview

The WG Toolkit is a reusable Python library maintained in the `aaif/working-group-chairs` repository that provides building blocks for working group operational scripts, including meeting minutes generation, report drafting, and attendance tracking across LFX MCP data[^evt-working-group-chairs-file-537f2936247b-4efa392f][^evt-working-group-chairs-file-b33563055168-489b9d89].

# Architecture / Specification

The toolkit comprises four modular components[^evt-working-group-chairs-file-537f2936247b-4efa392f]:

- `wg_toolkit.lfx`: Exposes `LfxConfig` and `LfxClient` supporting LFID OAuth authentication via the `mcp-remote` bridge or direct bearer tokens, suffix-based tool lookup, and `collect_pages` pagination over LFX MCP endpoints. Secrets such as `LFX_MCP_TOKEN` and `OPENAI_API_KEY` are explicitly withheld from helper child processes[^evt-working-group-chairs-file-537f2936247b-4efa392f].
- `wg_toolkit.transcripts`: Implements `Cue` parsing for WebVTT and plain text alongside `TranscriptDownloader`, which retrieves Zoom VTT files directly or falls back to headless Playwright execution via the recording web player[^evt-working-group-chairs-file-537f2936247b-4efa392f].
- `wg_toolkit.llm`: Exposes `ModelConfig` and `StructuredModelClient` to perform strict JSON Schema completions against OpenAI-compatible Chat Completions APIs with verification for transport errors, model refusal, and token truncation[^evt-working-group-chairs-file-537f2936247b-4efa392f].
- `wg_toolkit.common`: Provides ISO date validation, HTTPS URL verification, owner-only non-overwriting JSON persistence, and sanitized CLI error message handling[^evt-working-group-chairs-file-537f2936247b-4efa392f].

Working group repositories integrate the library as a path dependency managed by Python toolchains such as `uv`[^evt-working-group-chairs-file-537f2936247b-4efa392f].

[^evt-working-group-chairs-file-537f2936247b-4efa392f]: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/scripts/wg-toolkit/README.md
[^evt-working-group-chairs-file-b33563055168-489b9d89]: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/README.md
