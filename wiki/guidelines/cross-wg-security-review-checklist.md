---
type: guideline
title: Cross-WG Security Review Checklist
description: Operational framework and intake checklist evaluating security, privacy,
  identity, and commerce risks across AAIF working group deliverables.
resource: https://github.com/aaif/wg-security-and-privacy/pull/50
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:11:58.031526+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-50
  resource: https://github.com/aaif/wg-security-and-privacy/pull/50
  author: frmoretto
  last_modified: '2026-11-23T14:47:30+00:00'
---

# Overview

The Cross-WG Security Review Checklist provides an operational evaluation framework used by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) to audit deliverables from other technical workstreams for security, privacy, authorization, and data boundary controls.

The checklist coordinates domain-specific security criteria across working groups, ensuring deliverables account for threat models, privilege boundaries, and identity requirements prior to formal publication.

# Architecture / Specification

## Domain Inputs and Commerce Requirements

To evaluate domain-specialized systems, the checklist incorporates tailored requirement maps as input modules [^evt-wg-security-and-privacy-pr-50]. In particular, review requirements for agentic purchasing workflows define verification questions across each transaction step:

- **Agent Purchase Step Scrutiny**: Reviewers verify how proposals handle authentication, delegated payment authority, and mandate bounds during cart discovery, checkout negotiation, and payment execution [^evt-wg-security-and-privacy-pr-50].
- **Cross-Group Coordination**: Draft requirements submitted from the [Agentic Commerce Working Group](../working-groups/agentic-commerce.md) point of contact bridge purchase lifecycle specifications with baseline security invariants [^evt-wg-security-and-privacy-pr-50].

# Lifecycle History

- Submitted as draft input `workstreams/review-checklist/agentic-commerce-requirements.md` to link commercial purchasing steps with cross-cutting security evaluation questions [^evt-wg-security-and-privacy-pr-50].

# References

- [Agentic Commerce Capability Map](../resources/agentic-commerce-capability-map.md)
- [Security and Privacy Working Group](../working-groups/security-and-privacy.md)

[^evt-wg-security-and-privacy-pr-50]: https://github.com/aaif/wg-security-and-privacy/pull/50
