---
type: resource
title: Agent Observability Use Cases
description: Comprehensive catalog of agent observability use cases, cross-cutting
  telemetry requirements, and tamper-evident evidence retention models.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/68
tags:
- observability
- use-cases
- telemetry
- evidence
- gdpr
- retention
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:35:24.803627+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-68
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/68
  author: narko4u
  last_modified: '2026-11-02T06:27:39+00:00'
---

# Overview
The Agent Observability Use Cases catalog defines empirical scenarios, cross-cutting telemetry requirements, and verification criteria for monitoring autonomous AI systems across complex execution environments.[^evt-wg-observability-and-traceability-pr-68] It documents production requirements spanning conversational tracing, tool execution monitoring, and legal compliance bounds for long-term evidence storage.[^evt-wg-observability-and-traceability-pr-68]

# Architecture / Specification

## Evidence Store Storage Semantics and Retention
In forensic and consequential agent audit scenarios (such as use case E4), storage semantics must balance cryptographic tamper-evidence against statutory data protection regulations.[^evt-wg-observability-and-traceability-pr-68]
- **Retention Basis vs. Immutable Write-Once Storage**: Traditional write-once-read-many (WORM) storage is irreconcilable with identity-bearing authorization chains under GDPR (specifically Art. 17(1) right to erasure and Art. 5(1)(e) purpose storage limitations) and EU AI Act retention ceilings (Art. 19(1) for providers and Art. 26(6) for deployers). Evidence stores must enforce a declared retention basis rather than indefinite, immutable storage.[^evt-wg-observability-and-traceability-pr-68]
- **Verifiable Integrity without Indefinite Personal Data**: Tamper-evidence is preserved via cryptographic chain-linking and external trusted timestamping, confirming that records remain unaltered without freezing personal identifiers past authorized retention periods.[^evt-wg-observability-and-traceability-pr-68]
- **Typed Tombstones**: When personal identifiers or authorization records are purged under policy or legal mandate, the evidence store records a typed tombstone. This mechanism enables downstream verifiers to definitively distinguish an expired record from an invalid or maliciously incomplete record that omitted identity fields.[^evt-wg-observability-and-traceability-pr-68]

# References
- `../working-groups/observability-and-traceability.md`
- `../standards/evidence-record-spec.md`
- `../taxonomy/action-record.md`

[^evt-wg-observability-and-traceability-pr-68]: https://github.com/aaif/wg-observability-and-traceability/pull/68
