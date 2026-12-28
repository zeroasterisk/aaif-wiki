---
type: resource
title: WG Toolkit
description: Python library and client suite enabling AAIF working groups to authenticate
  against LFX MCP servers, extract Zoom transcripts, and execute structured LLM completions.
resource: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/scripts/wg-toolkit/README.md
tags:
- tooling
- governance
- lfx
- llm
- transcripts
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:13:42.001443+00:00'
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
WG Toolkit is a reusable Python library maintained in the `aaif/working-group-chairs` repository that provides foundational building blocks for Agentic AI Foundation working group automation scripts.[^evt-working-group-chairs-file-537f2936247b-4efa392f] It standardizes access to Linux Foundation (LFX) Model Context Protocol (MCP) meeting data, WebVTT transcript extraction from Zoom, and structured JSON completions from language models.[^evt-working-group-chairs-file-537f2936247b-4efa392f] The library serves as the shared substrate for operational workflows including automated meeting minutes generation, attendance summaries, and monthly reports across Foundation technical committees.[^evt-working-group-chairs-file-537f2936247b-4efa392f] [^evt-working-group-chairs-file-b33563055168-489b9d89]

# Architecture / Specification
WG Toolkit is structured into four primary modules designed for consumption by working group automation scripts:[^evt-working-group-chairs-file-537f2936247b-4efa392f]

- **`wg_toolkit.lfx`**: Provides `LfxConfig` and `LfxClient` handling LFID OAuth via a documented `mcp-remote` bridge or direct bearer tokens.[^evt-working-group-chairs-file-537f2936247b-4efa392f] It features automated cursor-based pagination via `collect_pages`, tool lookup by name suffix, and subprocess isolation that withholds environment secrets like `LFX_MCP_TOKEN` and `OPENAI_API_KEY` from third-party helper processes.[^evt-working-group-chairs-file-537f2936247b-4efa392f]
- **`wg_toolkit.transcripts`**: Implements `Cue` parsing for WebVTT and plain-text transcripts along with `TranscriptDownloader`.[^evt-working-group-chairs-file-537f2936247b-4efa392f] It executes direct HTTP downloads of Zoom recording VTT files with an automated headless Playwright browser fallback when recordings require playback-page scraping.[^evt-working-group-chairs-file-537f2936247b-4efa392f]
- **`wg_toolkit.llm`**: Contains `ModelConfig` and `StructuredModelClient` to issue strict JSON Schema inference requests against OpenAI-compatible Chat Completions endpoints, evaluating transport failures, model refusals, and token truncation prior to decoding.[^evt-working-group-chairs-file-537f2936247b-4efa392f]
- **`wg_toolkit.common`**: Implements common operational utilities including ISO timestamp and HTTPS URL validation, credential-redacted CLI error logging, and atomic, owner-only no-overwrite JSON file persistence.[^evt-working-group-chairs-file-537f2936247b-4efa392f]

Working groups consume the library by referencing the `aaif/working-group-chairs` repository path inside their script `pyproject.toml` configurations, optionally including the `[browser]` dependency extra if Playwright-based Zoom fallback is required.[^evt-working-group-chairs-file-537f2936247b-4efa392f] Operational usage complements skills such as [AAIF Working Group Meeting Notes](../skills/aaif-wg-meeting-notes.md) and [AAIF Working Group Monthly Report](../skills/aaif-wg-monthly-report.md) under the [Working Group Reporting Template](../guidelines/working-group-reporting-template.md).

# Lifecycle History
- **Repository Establishment**: Established as an open-source utility under `scripts/wg-toolkit/` in `aaif/working-group-chairs` to consolidate automation tools across working group chairs.[^evt-working-group-chairs-file-b33563055168-489b9d89]
- **LFX Integration**: Adopted by the Observability and Traceability Working Group and other Foundation committees to automate meeting records and transcript retrieval.[^evt-working-group-chairs-file-537f2936247b-4efa392f]

[^evt-working-group-chairs-file-537f2936247b-4efa392f]: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/scripts/wg-toolkit/README.md
[^evt-working-group-chairs-file-b33563055168-489b9d89]: https://github.com/aaif/working-group-chairs/blob/8f87f60854c20fc6acf909767ed9ab6199ed644a/README.md
