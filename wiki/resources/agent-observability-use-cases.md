---
type: resource
title: Agent Observability Use Cases
description: Comprehensive catalog of agent observability use cases, cross-cutting
  telemetry requirements, and audit storage retention specifications.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/68
tags:
- observability
- use-cases
- telemetry
- gdpr
- compliance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:04:45.542557+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-68
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/68
  author: narko4u
  last_modified: '2026-11-02T06:27:39+00:00'
---

# Overview
The Agent Observability Use Cases catalog defines core functional scenarios, telemetry requirements, and regulatory compliance constraints across agent lifecycle observability and tracing.[^evt-wg-observability-and-traceability-pr-68] It documents runtime monitoring, tool boundary interactions, and post-execution evidence retention requirements for enterprise and production agent deployments.[^evt-wg-observability-and-traceability-pr-68]

# Architecture / Specification
The specification outlines observability requirements across several critical operational categories, including forensic analysis, identity propagation, and compliance auditability.[^evt-wg-observability-and-traceability-pr-68]

Within the enterprise governance and audit use case (E4), evidence retention mandates balancing cryptographic tamper-evidence against statutory data protection rights:[^evt-wg-observability-and-traceability-pr-68]
- **Tamper-Evident Storage with Declared Retention Basis**: Replaces rigid write-once-read-many (WORM) storage requirements with cryptographic chain-linking and external timestamps.[^evt-wg-observability-and-traceability-pr-68] This permits verifying byte integrity without forcing personal identifiers (such as human approver identities) to be stored past permissible statutory periods under GDPR Article 17(1) and Article 5(1)(e).[^evt-wg-observability-and-traceability-pr-68]
- **Typed Tombstones**: When personal identifiers are redacted or purged under privacy policy or regulatory expiration, records must retain typed tombstones.[^evt-wg-observability-and-traceability-pr-68] These enable external verifiers to mathematically distinguish an expired, legally redacted field from an omission or malformed record.[^evt-wg-observability-and-traceability-pr-68]
- **Regulatory Alignment**: Reconciles the EU AI Act retention floors (Article 19(1) for providers, Article 26(6) for deployers) with personal data minimization mandates.[^evt-wg-observability-and-traceability-pr-68]

Related telemetry and evidence models include `../standards/evidence-record-spec.md` and `../working-groups/observability-and-traceability.md`.

# Lifecycle History
- PR #68 updated E4 storage clauses to formalize retention basis policies and typed tombstones over indefinite write-once constraints.[^evt-wg-observability-and-traceability-pr-68]

[^evt-wg-observability-and-traceability-pr-68]: https://github.com/aaif/wg-observability-and-traceability/pull/68
