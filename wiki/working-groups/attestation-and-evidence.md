---
type: working-group
title: Attestation and Evidence Working Group
description: Cross-cutting working group establishing standards, evidence classes,
  witness models, and independent verification protocols for agent actions and execution
  state.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
tags:
- attestation
- evidence
- verification
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:07:01.089064+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
  author: Pavan Sudheendra
  last_modified: '2026-12-10T11:41:43+00:00'
- id: evt-wg-identity-and-trust-pr-37
  resource: https://github.com/aaif/wg-identity-and-trust/pull/37
  author: RealAdii
  last_modified: '2026-12-11T12:30:07+00:00'
---

# Overview

The Attestation and Evidence Working Group defines standards, evidence hierarchies, witness frameworks, and verification mechanisms to prove that agent actions occurred as asserted [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]. Operating as a cross-cutting trust function within the Agentic AI Foundation, the group bridges runtime telemetry, cryptographic attestations, and external auditor verification requirements.

The group coordinates closely with [../working-groups/observability-and-traceability.md](observability-and-traceability) and [../working-groups/identity-and-trust.md](identity-and-trust).

# Architecture / Specification

### Functional Demarcation
The group's charter focuses on verifying records for external parties, compliance bodies, and auditors [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]. This contrasts with [../working-groups/observability-and-traceability.md](observability-and-traceability), which standardizes execution span formatting and telemetry ingestion. Key focus areas include:
- **90-Day Sandbox Pilot**: Launching a pilot to evaluate concrete attestation use cases against multi-agent deployments, including projects such as Agent Mesh and Agent-to-Agent (A2A) protocols [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].
- **Execution Integrity and Proofs**: Investigating trust guarantees when combining hardware-enforced trusted execution environments (TEEs) with verifiable execution proofs to preserve output integrity during attestation failure states [^evt-wg-identity-and-trust-pr-37].

# Lifecycle History

- **2026-12-10**: Established formal boundary agreement with Observability and Traceability WG and launched the 90-day sandbox pilot phase [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].

[^evt-wg-identity-and-trust-pr-37]: https://github.com/aaif/wg-identity-and-trust/pull/37
[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
