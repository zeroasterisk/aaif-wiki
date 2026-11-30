---
type: resource
title: Delegated Authority Conformance Cases
description: Conformance verification matrix and operational viewpoint evaluating
  authority delegation, attenuation, and Round 2 machine-readable case records.
resource: https://github.com/aaif/wg-identity-and-trust/pull/31
tags:
- identity
- conformance
- delegation
- authorization
- testing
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

The Delegated Authority Conformance Cases define an evaluation viewpoint and verification matrix assessing how agent runtimes model authority delegation, principal identity attestation, scope attenuation, and revocation [^evt-wg-identity-and-trust-pr-31]. Operated under the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), this suite pairs standardized test cases with concrete runtime baselines to reconcile behavioral claims with independent witness observations [^evt-wg-identity-and-trust-pr-31, ^evt-wg-identity-and-trust-issue-32].

# Architecture / Specification

The conformance suite structures verification across distinct rounds of evaluation against standardized reference cases [^evt-wg-identity-and-trust-pr-31]:

- **Baseline Mapping**: Implementations (such as the Radiolaria reference release) map operational behaviors across appendix test cases, identifying reproducible execution traces and unsupported scenarios [^evt-wg-identity-and-trust-pr-31].
- **Round 2 Case Record Format**: Machine-readable records (`case-record.schema.json`) capture structured state fields in accordance with §7 of the terms specification [^evt-wg-identity-and-trust-pr-31, ^evt-wg-identity-and-trust-issue-32]:
  - Start event metadata
  - Status version and age
  - Declared execution bounds
  - Refusal reason classifications
  - In-flight policy rules and execution outcomes
  - Cryptographic evidence digests (e.g., SHA-256 digests) and residual evaluations
- **Record Verification and Indexing**: Structured schemas are paired with dependency-free validators and verified maintainer roles to confirm submitted claims against replay bundles prior to publication in the conformance comparison index [^evt-wg-identity-and-trust-issue-32].

This format builds directly on [agent-identity-primitives](../standards/agent-identity-primitives.md) and aligns with [evidence-record-spec](../standards/evidence-record-spec.md).

# Lifecycle History

- Proposed via PR #31 and Issue #32 in `aaif/wg-identity-and-trust` by Vlad Kostitsyn (Alakris), introducing the Radiolaria baseline replay bundle, `case-record.schema.json`, and a maintainer role for Round 2 record verification [^evt-wg-identity-and-trust-pr-31, ^evt-wg-identity-and-trust-issue-32].

[^evt-wg-identity-and-trust-issue-32]: https://github.com/aaif/wg-identity-and-trust/issues/32
[^evt-wg-identity-and-trust-pr-31]: https://github.com/aaif/wg-identity-and-trust/pull/31
