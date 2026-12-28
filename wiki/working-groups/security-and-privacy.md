---
type: working-group
title: Security and Privacy Working Group
description: Technical working group establishing threat models, security design patterns,
  maintainer vulnerability paths, and baseline best practices.
resource: https://github.com/aaif/wg-security-and-privacy/pull/66
tags:
- security
- governance
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:29:20.586196+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-66
  resource: https://github.com/aaif/wg-security-and-privacy/pull/66
  author: awfrazer
  last_modified: '2026-12-28T08:01:44+00:00'
---

# Overview
The Security and Privacy Working Group establishes open threat models, security design patterns, baseline best practices, and vulnerability response guidance across agentic AI architectures[^evt-wg-security-and-privacy-pr-66]. It coordinates cross-working-group security reviews and develops reference controls for agent sandboxing, tool isolation, and credential boundaries.

# Architecture / Specification
The working group organizes its technical output across several core workstreams:
- **Best Practices Guide**: Baseline security engineering guidance; entered chair peer review under the Technical Committee output process in December 2026[^evt-wg-security-and-privacy-pr-66].
- **Design Patterns Catalog**: Reusable architectural patterns such as `../patterns/approval-checkpoint.md` and `../patterns/kill-switch.md` addressing authorization checkpoints, containment, and withdrawal before release[^evt-wg-security-and-privacy-pr-66].
- **Vulnerability Guidance**: Established that vulnerability management guidelines for AAIF project maintainers originate within this working group before proceeding to governance bodies[^evt-wg-security-and-privacy-pr-66].
- **Cross-Working-Group Security Reviews**: Standardized checklist for auditing external WG deliverables, coordinating with `../working-groups/attestation-and-evidence.md` and `../working-groups/taxonomy-and-landscape.md`[^evt-wg-security-and-privacy-pr-66].

# Lifecycle History
- **2026-12**: Monthly report recorded the Best Practices Guide advancing to chair peer review, while identifying blockers in PR review latency and open vulnerability reporting ownership[^evt-wg-security-and-privacy-pr-66].

[^evt-wg-security-and-privacy-pr-66]: https://github.com/aaif/wg-security-and-privacy/pull/66
