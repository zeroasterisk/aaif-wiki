---
type: taxonomy
title: Mandate
description: Explicit authorization defining an agent's delegated authority, commercial
  constraints, and operational bounds on behalf of a principal.
resource: https://github.com/aaif/wg-identity-and-trust/issues/10
tags:
- identity
- governance
- authorization
- taxonomy
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:36:34.324390+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-10
  resource: https://github.com/aaif/wg-identity-and-trust/issues/10
  author: smcd
  last_modified: '2026-09-23T23:55:33+00:00'
---

# Overview

In agentic architecture, a mandate is an explicit authorization artifact defining an agent's delegated authority, operational boundaries, and commercial constraints when acting on behalf of a principal.[^evt-wg-identity-and-trust-issue-10] It establishes programmatic bounds within which an autonomous agent or subagent is permitted to invoke tools, negotiate terms, or initiate transactions without triggering blocking escalations.

# Architecture / Specification

Within technical protocol layers such as AP2 or capability token systems, a mandate functions as a structured data object or capability token expressing permissions, budget thresholds, and expiration intervals.[^evt-wg-identity-and-trust-issue-10]

## Legal and Jurisdictional Disambiguation

Working group feedback emphasizes that the engineering concept of a mandate must be explicitly distinguished from legal terminology in cross-border and regulatory contexts:[^evt-wg-identity-and-trust-issue-10]

- **Civil-law jurisdictions**: A mandate denotes a formal contract of agency establishing legal representation and fiduciary liability, rather than a transient machine-readable capability record.[^evt-wg-identity-and-trust-issue-10]
- **European Digital Identity (EUDI) Framework**: A mandate specifically represents a standardized electronic attestation of attributes for powers of representation.[^evt-wg-identity-and-trust-issue-10]

Working groups have proposed incorporating jurisdictional metadata into authorization schemas to clarify whether a mandate artifact asserts purely local execution constraints or binds formal statutory agency.[^evt-wg-identity-and-trust-issue-10]

# Lifecycle History

- **Open discussions**: Flagged in Identity and Trust WG Issue #10 to introduce explicit jurisdictional scoping and prevent confusion with civil-law agency contracts.[^evt-wg-identity-and-trust-issue-10]

# References

- [Identity and Trust Working Group](../working-groups/identity-and-trust.md)
- [Agent Identity Primitives](../standards/agent-identity-primitives.md)
- [Legal Context Schema](../standards/legal-context-schema.md)

[^evt-wg-identity-and-trust-issue-10]: https://github.com/aaif/wg-identity-and-trust/issues/10
