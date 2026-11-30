---
type: working-group
title: Identity and Trust Working Group
description: Technical working group establishing vendor-neutral standards, verification
  models, and test vectors for agent identity, delegation, and trust verification.
resource: https://github.com/aaif/wg-identity-and-trust/pull/31
tags:
- identity
- working-group
- trust
- attestation
- authorization
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:40:56.913688+00:00'
sources:
- id: evt-wg-identity-and-trust-pr-31
  resource: https://github.com/aaif/wg-identity-and-trust/pull/31
  author: wlad232
  last_modified: '2026-11-30T04:50:02+00:00'
- id: evt-wg-identity-and-trust-issue-32
  resource: https://github.com/aaif/wg-identity-and-trust/issues/32
  author: wlad232
  last_modified: '2026-11-30T04:50:05+00:00'
---

# Overview

The AAIF Identity and Trust Working Group establishes vendor-neutral standards, architectural patterns, and conformance verification frameworks for agent identity, cryptographic attestation, authority delegation, and verifiable credentials [^evt-wg-identity-and-trust-pr-31]. The working group ensures that AI agents operate under verifiable mandates originating from authenticated principals without risking authority elevation or undetectable spoofing.

# Architecture / Specification

The working group manages several core initiatives across identity and attestation architectures:

- **Identity and Attestation Primitives**: Authoring specifications such as [agent-identity-primitives](../standards/agent-identity-primitives.md) and [agent-network-protocol](../standards/agent-network-protocol.md).
- **Conformance Evaluation (Round 2 Records)**: Developing the [delegated-authority-conformance-cases](../resources/delegated-authority-conformance-cases.md) matrix, evaluating runtime baselines (e.g., Radiolaria) against standardized appendix cases using machine-readable validation schemas (`case-record.schema.json`) [^evt-wg-identity-and-trust-pr-31, ^evt-wg-identity-and-trust-issue-32].
- **Clerical Maintainer Roles**: Utilizing designated maintainers to validate record formatting, compute SHA-256 evidence digests, manage replay bundles, and maintain cross-implementation comparison indexes while observing clear conflict-of-interest separations [^evt-wg-identity-and-trust-issue-32].

# Lifecycle History

Active working group within the AAIF. Ongoing work includes Round 2 conformance mapping and schema review introduced in PR #31 and Issue #32 [^evt-wg-identity-and-trust-pr-31, ^evt-wg-identity-and-trust-issue-32].

[^evt-wg-identity-and-trust-issue-32]: https://github.com/aaif/wg-identity-and-trust/issues/32
[^evt-wg-identity-and-trust-pr-31]: https://github.com/aaif/wg-identity-and-trust/pull/31
