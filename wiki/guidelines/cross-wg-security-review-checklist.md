---
type: guideline
title: Cross-WG Security Review Checklist
description: Operational framework and intake checklist evaluating cross-domain security
  boundaries, authority delegation, and inter-working-group architecture seams.
resource: https://github.com/aaif/wg-security-and-privacy/pull/55
tags:
- security
- governance
- review
- cross-wg
- commerce
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:02:50.133121+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-55
  resource: https://github.com/aaif/wg-security-and-privacy/pull/55
  author: frmoretto
  last_modified: '2026-12-01T05:45:31+00:00'
---

# Overview
The Cross-WG Security Review Checklist provides an operational mechanism for evaluating security, privacy, and trust boundaries across deliverables produced by Foundation working groups. Administered within the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) in coordination with the [Technical Committee](../governance/technical-committee.md), the checklist ensures technical alignment on authority delegation, runtime isolation, and operational interfaces across domains[^evt-wg-security-and-privacy-pr-55].

# Architecture / Specification

## Inter-Working-Group Operating Models
To structure reviews across Foundation efforts, the checklist framework documents the governance, contribution intake paths, meeting rhythms, and decision rules of each constituent group[^evt-wg-security-and-privacy-pr-55]:
- Operating norms and repository architectures across horizontal and vertical working groups[^evt-wg-security-and-privacy-pr-55].
- Traceable submission lifecycles ensuring cross-cutting security assertions are evaluated before normative standards progress through maturity stages[^evt-wg-security-and-privacy-pr-55].

## Agentic Commerce Integration Seams
A critical focus of the review framework concerns points of contact where autonomous purchasing and financial actions touch foundational trust boundaries[^evt-wg-security-and-privacy-pr-55]. Developed in dialogue with the [Agentic Commerce Working Group](../working-groups/agentic-commerce.md), the checklist tracks key architectural seams where agent-mediated transactions interface with other AAIF initiatives[^evt-wg-security-and-privacy-pr-55]:
- **Identity and Mandates**: Verification of agent payment authority against cryptographic mandates defined under [Identity and Trust](../working-groups/identity-and-trust.md)[^evt-wg-security-and-privacy-pr-55].
- **Execution Telemetry**: Auditability and non-repudiation of purchase invocations within telemetry structures governed by [Observability and Traceability](../working-groups/observability-and-traceability.md)[^evt-wg-security-and-privacy-pr-55].
- **Boundary Controls**: Verification of policy-enforcing gateways and isolated runtimes preventing unauthorized financial commitments or tool poisoning during checkout workflows[^evt-wg-security-and-privacy-pr-55].

# References
[^evt-wg-security-and-privacy-pr-55]: Pull request introducing notes on AAIF working group operations and Agentic Commerce cross-working-group seams (aaif/wg-security-and-privacy#55).
