---
type: pattern
title: Approval Checkpoint
description: Runtime governance pattern binding human or policy approval records to
  exact execution payloads and enforcing clock, digest, and failure semantics.
resource: https://github.com/aaif/wg-security-and-privacy/pull/44
tags:
- pattern
- governance
- security
- authorization
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:27:04.926545+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-44
  resource: https://github.com/aaif/wg-security-and-privacy/pull/44
  author: awfrazer
  last_modified: '2026-10-28T19:18:34+00:00'
- id: evt-wg-security-and-privacy-pr-45
  resource: https://github.com/aaif/wg-security-and-privacy/pull/45
  author: awfrazer
  last_modified: '2026-10-29T19:54:21+00:00'
---

# Overview

The Approval Checkpoint pattern binds authorization decisions—whether issued by human operators or automated policy evaluation services—directly to an immutable, cryptographically verifiable execution payload before execution proceeds.[^evt-wg-security-and-privacy-pr-44] It acts as a synchronous runtime enforcement barrier that verifies decision validity, signature authenticity, and scope limits against the specific tool call or system action about to execute.

# Architecture / Specification

An Approval Checkpoint operates at the runtime policy enforcement point (PEP), intercepting outgoing actions and validating them against an external Policy Decision Point (PDP) or signed approval token:[^evt-wg-security-and-privacy-pr-44]

- **Payload and Digest Verification**: In baseline catalog patterns, the enforcement point recomputes action digests from incoming requests to ensure content integrity; under argument minimization profiles such as [Control Surfaces for Agentic Harnesses](../standards/control-surfaces-for-agentic-harnesses.md), PDP evaluation compares client-asserted digests against pre-approved tokens.[^evt-wg-security-and-privacy-pr-44]
- **Temporal Validity**: Enforcement points evaluate authorization expiration windows against trusted clocks, accounting for clock skew tolerance parameters or adhering to strict server timestamp matching.[^evt-wg-security-and-privacy-pr-44]
- **Outcome Handling**: Evaluation categorizes results into approval matches, non-matches, integrity mismatches, and infrastructure unavailability; profile implementations often map integrity failures and PDP timeouts into deterministic `fail_closed_deny` states.[^evt-wg-security-and-privacy-pr-44]

# Lifecycle History

- **2026**: Formally integrated into the Security and Privacy design patterns catalog, with active reconciliation against harness control surface profiles regarding digest minimization and failure-mode taxonomies.[^evt-wg-security-and-privacy-pr-44] [^evt-wg-security-and-privacy-pr-45]

[^evt-wg-security-and-privacy-pr-44]: https://github.com/aaif/wg-security-and-privacy/pull/44
[^evt-wg-security-and-privacy-pr-45]: https://github.com/aaif/wg-security-and-privacy/pull/45
