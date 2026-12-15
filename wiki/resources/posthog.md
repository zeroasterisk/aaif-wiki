---
type: resource
title: PostHog Agent Telemetry Reference Architecture
description: Product analytics telemetry sink and ingestion architecture capturing
  behavioral agent events under regex PII redaction and direct Capture API transport.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-POSTHOG.md
tags:
- observability
- telemetry
- analytics
- posthog
- goose
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:02:42.998064+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-POSTHOG.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

PostHog functions as an external behavioral telemetry sink and product analytics platform for autonomous AI agent frameworks, capturing structured usage events, funnel transitions, and error states [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75]. Within the Agentic AI Foundation observability landscape, PostHog exemplifies an agent telemetry sink operating outside the execution harness to process lifecycle events and feature flags [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

As demonstrated in reference implementations such as [Goose](../resources/goose.md), agent runtimes integrate directly with PostHog's Capture API via standard HTTPS POST requests, avoiding bulky client SDK dependencies while enforcing local sanitization of sensitive runtime data [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

# Architecture / Specification

### Ingestion Surface

Agent harnesses interact with PostHog via its HTTP ingestion endpoint (`/capture/`) over TLS [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75]:

- **Direct Transport:** Agents bypass heavy client libraries and directly construct JSON payloads targeting `us.i.posthog.com/capture/` or `eu.i.posthog.com/capture/` [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- **Payload Structure:** Events map to a `CaptureEvent` schema containing `api_key` (project key `phc_*`), `event` name (e.g., `session_start`, `error`), a pseudonymous `distinct_id` UUID generated locally on disk, structured custom `properties`, and an ISO 8601 `timestamp` [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- **Backend Pipeline:** Ingested events flow through an Apache Kafka buffering layer into ClickHouse columnar storage, correlating distinct IDs into persistent person profiles [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

### Privacy and Sanitization

To prevent leaking credentials, personal data, or proprietary source code into analytics sinks, client-side telemetry modules enforce pre-egress sanitization [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75]:

- Telemetry modules (such as `posthog.rs` in Goose) execute deterministic regex filter pipelines against outbound event properties [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- Sanitization filters strip local file paths, authentication tokens, API keys, email addresses, and raw system identifiers before payload serialization [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].
- The identifier `distinct_id` uses random UUID v4 values persisted to disk, avoiding association with OS usernames, IP addresses, or hardware MAC addresses [^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75].

# References

- [Goose Runtime](../resources/goose.md)
- [OpenTelemetry](../resources/opentelemetry.md)
- [Observability & Traceability Working Group](../working-groups/observability-and-traceability.md)

[^evt-wg-observability-and-traceability-file-d36a782a2588-bde0dd75]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-POSTHOG.md
