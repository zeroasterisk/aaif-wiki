---
type: working-group
title: Attestation and Evidence Working Group
description: Cross-cutting AAIF working group establishing standards, evidence classes,
  Merkle execution trees, and tamper-evident runtime attestation.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
tags:
- working-group
- attestation
- evidence
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:44:30.253617+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-31f43c229316-28caca57
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview
The Attestation and Evidence Working Group is a proposed technical group within the Agentic AI Foundation established to define standardized evidence records, cryptographic attestation mechanisms, and tamper-evident audit substrates for autonomous agent workflows. It bridges runtime observation, security guardrails, and regulatory verification.

# Architecture / Specification
The working group proposal targets core attestation challenges in multi-agent and tool-augmented systems:

- **Evidence Data Model**: Establishes testable schemas such as the [Evidence Record Spec](../standards/evidence-record-spec.md) to record agent observations, execution proofs, and runtime decisions.
- **Attestation Frameworks**: Defines verifiable delegation proofs, cryptographic claims, and audit surfaces required by governance and security policies.
- **Cross-WG Collaboration**: Coordinates closely with the [Observability and Traceability Working Group](observability-and-traceability.md), [Security and Privacy Working Group](security-and-privacy.md), and [Governance, Risk, and Regulatory Working Group](governance-risk-and-regulatory.md).

# Lifecycle History
- **October 2026**: Steve Meyer submitted the initial proposal for an Attestation working group or workstream to the Technical Committee and working group chairs[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57].
- **November 2026**: Tracked under issue #6 in `aaif/working-group-proposals` with consideration for a 90-day experimental model; Matthew Khouzam volunteered as interim co-chair under Ericsson's Gold membership to fulfill tier sponsorship requirements[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
