---
type: resource
title: Agentic AI Threat Modeling Gap Analysis and Framework Design
description: Comparative gap analysis evaluating established security frameworks against
  eight agentic threat categories to identify architectural voids.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md
tags:
- security
- threat-modeling
- owasp
- mitre-atlas
- csa-maestro
- nist
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:43:27.301080+00:00'
sources:
- id: evt-wg-security-and-privacy-file-bc22580e2387-ad459308
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md
  author: Alex Frazer
  last_modified: '2026-09-30T10:38:42-04:00'
- id: evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/threat-modeling/README.md
  author: Alex Frazer
  last_modified: '2026-09-30T10:38:42-04:00'
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-5484c59b
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-09-30T10:31:34-04:00'
---

# Overview
The Agentic AI Threat Modeling Gap Analysis and Framework Design report (Deliverable 2 of the Security & Privacy Working Group) evaluates established AI security frameworks to determine whether they adequately address threats unique to autonomous agentic architectures [^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85] [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]. Led by Fernando Lucktemberg and Alon Mazor, the analysis evaluates OWASP (LLM Top 10 and Agentic ASI01–ASI10), MITRE ATLAS, CSA MAESTRO, and NIST AI RMF across eight distinct threat areas [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

# Architecture / Specification
The report structures its methodology across three complementary analytical lenses: developer-facing control classifications (OWASP), SOC-facing adversary techniques (MITRE ATLAS), and architect-facing layer modeling (CSA MAESTRO 7-layer stack) [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

The evaluation covers eight agentic threat domains:
1. Memory and context poisoning [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
2. Multi-agent persuasion [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
3. Agent sabotage, derailment, and rogue behavior [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
4. Tool invocation risks [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
5. [Excessive agency](../taxonomy/excessive-agency.md) and blast radius containment [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
6. Delegated authorization boundaries [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
7. Supply chain integrity, including prompt provenance and tool manifests [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
8. Commerce and payment-agent risks [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]

The report concludes that existing frameworks provide adequate general vulnerability taxonomy and advises against authoring a redundant threat taxonomy. Instead, it recommends targeting five concrete technical gaps for new WG work, establishing handoffs for delegated authorization to the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), and resolving jurisdiction over non-adversarial failures with the [Accuracy and Reliability Working Group](../working-groups/accuracy-and-reliability.md) [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

# Lifecycle History
Originated in the threat-modeling workstream of the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) in mid-2026, reaching Draft v0.1 review status in late September 2026 [^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85] [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

# References
- Working Group Deliverable: DRAFT-agentic-ai-threat-modeling-gap-analysis.md [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
- Workstream Documentation: workstreams/threat-modeling/README.md [^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85]

[^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/threat-modeling/README.md
[^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md
