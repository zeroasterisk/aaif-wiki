---
type: guideline
title: Cross-WG Security Review Checklist
description: Lightweight review checklist and operational intake framework enabling
  the Security and Privacy Working Group to evaluate specifications and architectures.
resource: https://github.com/aaif/wg-security-and-privacy/pull/64
tags:
- security
- privacy
- review
- checklist
- guidelines
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:27:07.695842+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-64
  resource: https://github.com/aaif/wg-security-and-privacy/pull/64
  author: tinatsou
  last_modified: '2026-12-25T21:23:43+00:00'
---

# Overview
The Cross-WG Security Review Checklist is an operational intake and evaluation guide used by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) to review emerging specifications, reference architectures, and tool interfaces across foundation workstreams [^evt-wg-security-and-privacy-pr-64]. It provides structured criteria to prevent credential leaks, unauthorized scope expansion, and hardware identity exposure.

# Architecture / Specification
The review methodology structures evaluation across key operational checkpoints:
- **Pre-Authentication Attestation Controls**: Audits whether servers disclose hardware-bound identities or platform claims prior to authenticating client requests, preventing identity leaks when a tool call is subsequently denied [^evt-wg-security-and-privacy-pr-64].
- **Disclosure Matrix and Acceptance Scenarios**: Employs acceptance test cases tracking recipient observations from initial response through retries, logging, and data retention, differentiating permitted disclosures from confirmed leaks [^evt-wg-security-and-privacy-pr-64].
- **Authority and Context Separation**: Enforces isolation between observation telemetry handoffs and operational purchase authority across reconnection and retry loops [^evt-wg-security-and-privacy-pr-64].

# Related Concepts
- [Attested Isolated Runtime](../patterns/attested-isolated-runtime.md)
- [Security and Privacy Working Group](../working-groups/security-and-privacy.md)
- [Inherited Security Floor](../patterns/inherited-security-floor.md)

[^evt-wg-security-and-privacy-pr-64]: https://github.com/aaif/wg-security-and-privacy/pull/64
