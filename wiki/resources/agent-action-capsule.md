---
type: resource
title: Agent Action Capsule
description: Protocol and tamper-evident evidence envelope sealing agent execution
  parameters, regulatory policy, and verification seams with distributed telemetry.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/67
tags:
- observability
- evidence
- telemetry
- opentelemetry
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:04:21.009595+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-67
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/67
  author: StevenMih
  last_modified: '2026-10-28T17:14:13+00:00'
---

# Overview

The Agent Action Capsule (AAC) is a tamper-evident evidence envelope specification designed to seal agent execution parameters, regulatory policy attestations, and execution receipts.[^evt-wg-observability-and-traceability-pr-67] It establishes cryptographic binding between non-deterministic agent tool invocations and verifiable offline records of authorization and outcome.

# Architecture / Specification

To bridge runtime traces and signed records, five integration seams define how capsules interface with OpenTelemetry GenAI telemetry conventions:[^evt-wg-observability-and-traceability-pr-67]

- **Span to Record Join:** Establishes unambiguous identifiers linking distributed trace spans directly to sealed action capsules.[^evt-wg-observability-and-traceability-pr-67]
- **Decision and Approval:** Correlates authorization checkpoints, policy evaluations, and human approval artifacts alongside runtime trace spans.[^evt-wg-observability-and-traceability-pr-67]
- **Effect Target and Status:** Records external resource state transitions and execution outcome statuses within the signed envelope.[^evt-wg-observability-and-traceability-pr-67]
- **Evidence Origin:** Documents the provenance and attestation source of observation records supporting the agent's context and tool dispatch.[^evt-wg-observability-and-traceability-pr-67]
- **Integrity Without Disclosure:** Permits downstream verification of action integrity and policy boundaries without exposing sensitive payload data.[^evt-wg-observability-and-traceability-pr-67]

# Lifecycle History

Developed in coordination with the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md). In October 2026, Pull Request #67 proposed five explicit telemetry seams to harmonize OpenTelemetry GenAI semantic conventions with the AAC and [evidence-record-spec](../standards/evidence-record-spec.md).[^evt-wg-observability-and-traceability-pr-67]

# References

- OpenTelemetry GenAI Telemetry Seams to AAC and Evidence Layer Proposal [^evt-wg-observability-and-traceability-pr-67]

[^evt-wg-observability-and-traceability-pr-67]: https://github.com/aaif/wg-observability-and-traceability/pull/67
