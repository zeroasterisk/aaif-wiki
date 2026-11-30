---
type: resource
title: PostHog Agent Analytics Reference Architecture
description: Product analytics telemetry sink and ingestion architecture capturing
  behavioral agent events, session starts, and usage metrics with client-side sanitization.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-POSTHOG.md
tags:
- observability
- analytics
- telemetry-sink
- privacy
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:48:37.455445+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-POSTHOG.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

PostHog functions as an agent telemetry backend and product analytics sink, capturing user adoption, session engagement, and behavioral lifecycle events from agent runtimes [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75]. In architectures such as the Goose agent framework, PostHog provides non-invasive behavioral telemetry via a direct Capture API without requiring heavy proprietary SDKs [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

# Architecture / Specification

### Ingestion Pipeline
- **Agent Runtime Integration**: Runtimes like Goose embed a dedicated telemetry module (`posthog.rs`) that tracks persistent anonymous UUID installation tokens, builds events (`session_start`, `error`, `onboarding_*`), and strips PII [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- **Client-Side Sanitization**: Regex sanitizers redact absolute file paths, API keys, tokens, emails, and identifiers before network transmission [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- **Payload Structure**: Events are submitted over HTTPS POST to `/capture/` containing `api_key`, `event`, `distinct_id`, contextual properties, and timestamps [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- **Backend Pipeline**: Ingests through Kafka into ClickHouse event tables and maps distinct IDs to behavioral person profiles [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

### Operational Characteristics
- **Decoupled Architecture**: Telemetry runs as fire-and-forget HTTP POST requests, minimizing agent runtime disruption [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- **Deployment Options**: Supports multi-tenant cloud endpoints (`us.i.posthog.com`, `eu.i.posthog.com`) or self-hosted instances [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

# Lifecycle History

- Evaluated by the Observability and Traceability Working Group in reference architecture `AAIF-REF-ARCH-POSTHOG.md` [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

[^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-POSTHOG.md
