---
type: resource
title: Agentic AI Threat Modeling Gap Analysis
description: Evaluation framework assessing established AI security models against
  agentic-specific threats to define open industry baselines.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
tags:
- threat-modeling
- security
- gap-analysis
- mitre-atlas
- owasp
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:17:39.410204+00:00'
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
The Agentic AI Threat Modeling Gap Analysis is a technical evaluation framework developed by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) to assess existing cybersecurity and artificial intelligence risk frameworks against agent-specific threat vectors [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]. Co-led by Alon Mazor and Fernando Lucktemberg, the document was merged on 2026-09-30 as Draft v0.1 and registered at `deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md` [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

The analysis examines how legacy AI security matrices address autonomous execution loops, delegated authority, and runtime tool interactions, establishing a baseline for targeted standardization across AAIF workstreams [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

# Architecture / Specification
The gap analysis systematically evaluates four prominent industry risk frameworks across eight distinct agentic threat categories:
- **Assessed Frameworks**: OWASP (Top 10 for LLMs / AI), MITRE ATLAS, CSA MAESTRO, and the NIST AI Risk Management Framework (AI RMF) [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].
- **Methodology and Baseline Recommendation**: Recommends adopting the evaluated external frameworks as the working group's foundational classification taxonomy while concentrating new technical work strictly on agentic gaps uncovered during the analysis [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].
- **Operational Cadence**: Supported by dedicated bi-weekly threat modeling working sessions starting October 2026, interleaved with the best practices track to ensure continuous bidirectional feedback [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

# Lifecycle History
- **2026-06**: Threat modeling workstream established within the Security and Privacy Working Group [^evt-wg-security-and-privacy-file-440eb159591a-c575359e].
- **2026-07**: First draft opened as PR #8 [^evt-wg-security-and-privacy-file-440eb159591a-c575359e].
- **2026-09-30**: PR #8 merged as Draft v0.1 deliverable, initiating dedicated threat modeling sessions scheduled alongside the best practices workstream [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
