---
type: resource
title: Authority-at-Dispatch Conformance Catalogue
description: Proposed evaluation catalogue entry and verification workflow testing
  agent execution traces against versioned contract identifiers and freshness limits.
resource: https://github.com/aaif/wg-identity-and-trust/pull/17
tags:
- identity
- trust
- conformance
- delegation
- evidence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:55:16.256478+00:00'
sources:
- id: evt-wg-identity-and-trust-pr-17
  resource: https://github.com/aaif/wg-identity-and-trust/pull/17
  author: astrogilda
  last_modified: '2026-10-10T23:53:46+00:00'
---

# Overview

The Authority-at-Dispatch Conformance Catalogue is a proposed evaluation framework and benchmarking workflow developed within the [Identity and Trust Working Group](../working-groups/identity-and-trust.md) to verify that agent execution traces carry valid, unexpired delegated authority contracts at runtime dispatch.[^evt-wg-identity-and-trust-pr-17] Developed in response to working group requirements for freshness and contract versioning, the catalogue establishes automated reader checks that reject execution traces lacking explicit authority parameters.[^evt-wg-identity-and-trust-pr-17]

# Architecture / Specification

## Verification Rules

The catalogue entry formalizes trace verification constraints for delegated agent actions:[^evt-wg-identity-and-trust-pr-17]

- **Versioned Contract Identifiers**: Every ingested trace must write one versioned contract identifier. Trace reader tools are configured to fail closed and reject any submission lacking this identifier.[^evt-wg-identity-and-trust-pr-17]
- **Evidence Age and Freshness Limits**: Authority records must explicitly carry their age and respect deployed freshness limits at the point of dispatch.[^evt-wg-identity-and-trust-pr-17]
- **Reference Case Mapping**: Maps reference delegation test cases against empirical trace runs, pinning benchmark implementations including MintID, Proofable, and Alakris.[^evt-wg-identity-and-trust-pr-17]
- **Observer Reader Workflow**: Integrates an automated workflow running the reader component from `probityai/agent-evidence-observer` at a pinned commit to execute reference suites and enforce trace rejection deterministically.[^evt-wg-identity-and-trust-pr-17]

# Lifecycle History

Proposed in October 2024 via pull request #17 to `aaif/wg-identity-and-trust` as an extension to existing delegated-authority conformance work.[^evt-wg-identity-and-trust-pr-17]

# References

- [WG Identity and Trust PR #17](https://github.com/aaif/wg-identity-and-trust/pull/17)
- [Identity and Trust Working Group](../working-groups/identity-and-trust.md)
- [Delegated Authority Conformance Cases](../resources/delegated-authority-conformance-cases.md)

[^evt-wg-identity-and-trust-pr-17]: https://github.com/aaif/wg-identity-and-trust/pull/17
