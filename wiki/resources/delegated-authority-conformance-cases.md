---
type: resource
title: Delegated Authority Conformance Cases
description: Empirical test suite verifying agent delegation chains against Reference
  Architecture v1 invariants and standardized case-record schemas.
resource: https://github.com/aaif/wg-identity-and-trust/pull/31
tags:
- resource
- identity
- delegation
- conformance
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:01:51.325984+00:00'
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

The Delegated Authority Conformance Cases suite is an empirical verification harness maintained within `../working-groups/identity-and-trust.md`. It provides standard test vectors, replay traces, and machine-readable case records that evaluate whether agent runtime implementations correctly enforce delegated boundaries, validate cryptographic mandates, and respect refusal policies across delegation chains.

The test suite serves as the reference benchmark for implementations adhering to foundational identity specifications including `../standards/agent-identity-primitives.md`.

# Architecture / Specification

The suite standardizes machine-verifiable records for delegation scenarios through a formal schema format (`case-record.schema.json`) equipped with dependency-free verification [^evt-wg-identity-and-trust-pr-31] [^evt-wg-identity-and-trust-issue-32]:
- **Record Fields**: Standardized fields encode the initiating event, status version and timestamp age, declared authority bound, refusal justification, active policy evaluation state, and residual parameters [^evt-wg-identity-and-trust-pr-31].
- **Cryptographic Evidence Digest**: Records link execution outcomes directly to tamper-evident SHA-256 evidence digests, ensuring independent verifiability without relying on harness self-reporting [^evt-wg-identity-and-trust-pr-31] [^evt-wg-identity-and-trust-issue-32].
- **Baseline Replay Bundles**: Conformance mappings trace implementation results (such as the Radiolaria reference release) across standard appendix test cases, documenting supporting source paths and identifying edge-case delegation gaps [^evt-wg-identity-and-trust-pr-31] [^evt-wg-identity-and-trust-issue-32].

# Lifecycle History

Following initial Round 1 appendix development, Round 2 introduced structured machine-readable validation schemas and dedicated maintainer roles for incoming vendor records and SHA-256 digest indexes [^evt-wg-identity-and-trust-pr-31] [^evt-wg-identity-and-trust-issue-32].

[^evt-wg-identity-and-trust-issue-32]: https://github.com/aaif/wg-identity-and-trust/issues/32
[^evt-wg-identity-and-trust-pr-31]: https://github.com/aaif/wg-identity-and-trust/pull/31
