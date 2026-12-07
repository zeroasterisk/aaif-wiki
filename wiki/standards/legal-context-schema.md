---
type: standard
title: Legal Context Schema
description: Interoperable schema encoding jurisdiction identifiers, delegations of
  authority, and compliance boundaries for agent execution governance.
resource: https://github.com/aaif/wg-governance-risk-and-regulatory/pull/17
tags:
- compliance
- governance
- schema
- jurisdiction
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:47:47.691021+00:00'
sources:
- id: evt-wg-governance-risk-and-regulatory-pr-17
  resource: https://github.com/aaif/wg-governance-risk-and-regulatory/pull/17
  author: smcd
  last_modified: '2026-12-03T08:24:23+00:00'
---

# Overview
The Legal Context Schema is a draft specification incubated within the [Governance, Risk, and Regulatory Working Group](../working-groups/governance-risk-and-regulatory.md) establishing structured metadata to express regulatory jurisdictions, delegation limits, and legal boundaries across agent workflows [^evt-wg-governance-risk-and-regulatory-pr-17]. It enables runtime agents, gateways, and policy engines to evaluate cross-border restrictions, delegated legal authority, and compliance invariants deterministically.

# Architecture / Specification
The schema organizes governance metadata around a unique `legal_context_id`, binding operational spans to formal regulatory constraints [^evt-wg-governance-risk-and-regulatory-pr-17]:
- **Jurisdiction Identifiers**: Encodes sovereign jurisdictions and sub-jurisdictions utilizing ISO 3166 codes and candidate `urn:ungovr:` identifiers for entities outside standard country codes [^evt-wg-governance-risk-and-regulatory-pr-17].
- **Delegation of Authority**: Defines explicitly delegated mandates, subagent inheritance rules, and contractual authority limits [^evt-wg-governance-risk-and-regulatory-pr-17].
- **Compliance Boundaries**: Sets engine invariants and permissible actions, aligning operational telemetry with legal records across Layer 2 boundary frameworks [^evt-wg-governance-risk-and-regulatory-pr-17].
- **Ecosystem Interoperability**: Integrates with TRACE applicability assessments, GovOps jurisdiction extensions, and Cedar policy store specifications [^evt-wg-governance-risk-and-regulatory-pr-17].

# Lifecycle History
PR #17 in `aaif/wg-governance-risk-and-regulatory` introduced the initial discussion draft and JSON Schema in Appendix A to establish a unified vocabulary connecting policy constraints with the [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md) and [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) [^evt-wg-governance-risk-and-regulatory-pr-17].

[^evt-wg-governance-risk-and-regulatory-pr-17]: https://github.com/aaif/wg-governance-risk-and-regulatory/pull/17
