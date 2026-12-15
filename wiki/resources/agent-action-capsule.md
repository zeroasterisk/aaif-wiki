---
type: resource
title: Agent Action Capsule
description: Open protocol and verifiable evidence format enabling agents to seal,
  request, and offline-verify signed action records across institutional boundaries
  without central registries.
resource: https://github.com/aaif/project-proposals/issues/80
tags:
- evidence
- verification
- attestation
- audit
- protocol
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:08:44.162205+00:00'
sources:
- id: evt-project-proposals-issue-80
  resource: https://github.com/aaif/project-proposals/issues/80
  author: StevenMih
  last_modified: '2026-12-14T20:12:51+00:00'
---

# Overview
Agent Action Capsule is an open protocol, verifiable data format, and offline verification framework enabling autonomous agents to request, exchange, and verify signed records of cross-boundary actions.[^evt-project-proposals-issue-80] Proposed as an Agentic AI Foundation Sandbox project by S. Mih and Action State Group, the project addresses cross-organizational agent interactions where counterparties must audit external agent execution, attempts, and refusals without relying on centralized platform registries or proprietary logs.[^evt-project-proposals-issue-80]

# Architecture / Specification
The specification is divided into an atomic signed record format and an evidence request protocol:[^evt-project-proposals-issue-80]
- **Capsule Record**: A signed record documenting who acted, under what mandate, what operation was executed, and what evidence supports it.[^evt-project-proposals-issue-80] Each capsule commits to content by digest, uses the cryptographic hash of its own bytes as its identifier, and supports bilateral attestation wherein both parties to an action seal independent capsules.[^evt-project-proposals-issue-80]
- **Evidence Request Protocol**: A standardized interaction layer allowing one party to request exact action records over HTTP, MCP, Agent2Agent (A2A), or asynchronous message mailboxes, returning a verifiable disclosure bundle, a signed refusal, or a cryptographically recorded absence.[^evt-project-proposals-issue-80]
- **Core Functional Verbs**: Organizes implementation around four operations: `RECORD` (harness hooks capturing actions), `ASK` (evidence request querying), `VERIFY` (offline deterministic validation across Python, TypeScript, Go, and Rust via COSE receipts and checkpointed local logs), and `SHOW` (human-readable inspection).[^evt-project-proposals-issue-80]
- **Accountability Composition Model**: Aligns with the four-profile composition framework addressing `CAN` (authorization), `WHO` (human principal attribution), `WHAT` (boundary and effect records), and `AUDIT` (runtime enforcement integrity).[^evt-project-proposals-issue-80]
- **Standards Foundations**: Builds directly upon IETF SCITT architecture (RFC 9943) and COSE Receipts (RFC 9942), referencing OpenTelemetry traces, in-toto attestations, and W3C Verifiable Credentials by digest.[^evt-project-proposals-issue-80]

# References
- Domain concepts: [Action Record](../taxonomy/action-record.md), [ambit](../resources/ambit.md)
- Working groups: [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md), [Identity and Trust Working Group](../working-groups/identity-and-trust.md), [Agentic Commerce Working Group](../working-groups/agentic-commerce.md)

[^evt-project-proposals-issue-80]: https://github.com/aaif/project-proposals/issues/80
