---
type: resource
title: Agentic AI Threat Modeling Gap Analysis and Framework Design
description: Research deliverable evaluating existing AI threat modeling frameworks
  against agentic-specific threat areas and establishing baseline taxonomy requirements.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
tags:
- resource
- threat-modeling
- security
- gap-analysis
- mitre-atlas
- owasp
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:52:21.926171+00:00'
sources:
- id: evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
  author: Alex Frazer
  last_modified: '2026-10-09T08:54:25-06:00'
- id: evt-wg-security-and-privacy-pr-25
  resource: https://github.com/aaif/wg-security-and-privacy/pull/25
  author: awfrazer
  last_modified: '2026-10-09T14:54:26+00:00'
---

# Overview
The Agentic AI Threat Modeling Gap Analysis and Framework Design is an evaluative research deliverable produced by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) analyzing existing threat modeling frameworks against agentic-specific vulnerability domains.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1] Led by Alon Mazor and Fernando Lucktemberg, the deliverable merged on September 30, 2026 as Draft v0.1 via PR #8, registered under `deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md`.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]

# Architecture / Specification
The gap analysis evaluates four prominent cybersecurity and artificial intelligence frameworks across eight agentic threat surfaces:
- **Baseline Frameworks**: Evaluates OWASP Top 10 for LLMs, MITRE ATLAS, Cloud Security Alliance (CSA) MAESTRO, and the NIST AI Risk Management Framework (AI RMF).[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]
- **Synthesis Recommendation**: Recommends adopting established frameworks as an overarching classification baseline while directing new Foundation engineering efforts toward distinct agentic vulnerabilities, including multi-turn tool misuse, dynamic goal divergence, and cross-session memory poisoning.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]

# Lifecycle History
Drafting commenced in mid-2026 following workstream organization, with the initial draft open for review through PR #8.[^evt-wg-security-and-privacy-file-440eb159591a-c575359e] Following community review, the document merged as Draft v0.1 on September 30, 2026.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1] Working group threat modeling sessions were scheduled starting October 2026 to interleave with the best practices workstream and operationalize the framework recommendations.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]

# References
- [Security and Privacy Working Group](../working-groups/security-and-privacy.md)
- [Agentic AI Security Best Practices Guide](../guidelines/agentic-ai-security-best-practices.md)

[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
