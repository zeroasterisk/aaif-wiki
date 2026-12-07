---
type: resource
title: 'Agentic AI Threat Modeling: Gap Analysis and Framework Design'
description: Comparative gap analysis evaluating established AI security frameworks
  against eight agentic threat domains to identify gaps requiring new AAIF standards.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/threat-modeling/README.md
tags:
- threat-modeling
- security
- owasp
- mitre-atlas
- csa-maestro
- nist-ai-rmf
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:10:03.365655+00:00'
sources:
- id: evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/threat-modeling/README.md
  author: Alex Frazer
  last_modified: '2026-09-30T10:38:42-04:00'
- id: evt-wg-security-and-privacy-file-a9e41c531556-11747157
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/README.md
  author: Alex Frazer
  last_modified: '2026-09-30T10:38:42-04:00'
- id: evt-wg-security-and-privacy-file-bc22580e2387-ad459308
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md
  author: Alex Frazer
  last_modified: '2026-09-30T10:38:42-04:00'
---

# Overview
Agentic AI Threat Modeling: Gap Analysis and Framework Design (Deliverable 2 of the Security and Privacy Working Group) evaluates existing cybersecurity and AI risk frameworks against the distinct failure modes of autonomous agents [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]. Led by Fernando Lucktemberg (SAP) and Alon Mazor (Ocean Security), the analysis investigates whether frameworks such as OWASP, MITRE ATLAS, CSA MAESTRO, and NIST AI RMF sufficiently cover agentic threats or whether novel frameworks must be designed [^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85][^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

# Architecture / Specification
The gap analysis evaluates three primary analytical frameworks in combination to provide developer controls, SOC detection rules, and architectural hardening models [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]:
- **OWASP**: Developer-oriented controls combining the OWASP Top 10 for LLM Applications and the OWASP Top 10 for Agentic Applications 2026 (ASI01–ASI10) [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].
- **MITRE ATLAS**: Adversarial technique coding (AML.T techniques) providing detection telemetry and red-team specifications across a six-stage attack lifecycle [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].
- **CSA MAESTRO**: Seven-layer architectural reference model (L1 Foundation Models to L7 Agent Ecosystem, with L6 Security and Compliance spanning vertically) [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].
- **Supplementary Governance**: NIST AI RMF 1.0, NIST IR 8596 Cyber AI Profile, ISO/IEC 42001:2023, and the CSA AI Controls Matrix v1.0 [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

The evaluation spans eight agentic threat categories: memory and context poisoning, multi-agent persuasion, agent sabotage/derailment/rogue agents, tool invocation risk, excessive agency and blast radius containment, delegated authorization boundaries, supply chain integrity, and commerce/payment-agent risk [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

The report concludes that while existing models adequately categorize known vulnerabilities, concrete voids exist requiring new AAIF work: five technical areas requiring original architectural specifications, two cross-group governance handoffs (delegating authorization boundaries to [Identity and Trust](../working-groups/identity-and-trust.md) and commercial payment risk to [Agentic Commerce](../working-groups/agentic-commerce.md)), and a jurisdictional interface with the [Accuracy and Reliability Working Group](../working-groups/accuracy-and-reliability.md) over non-adversarial derailment [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308].

# Lifecycle History
Initiated in mid-2026 to establish the empirical baseline for Deliverable 3 (Design Patterns Catalog) and Deliverable 4 (Best Practices Guide) [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]. The draft report was reviewed across summer 2026 and finalized for working group review in late September 2026 [^evt-wg-security-and-privacy-file-d7a6875f36a3-5484c59b][^evt-wg-security-and-privacy-file-a9e41c531556-11747157].

# References
- Deliverable document: `deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md` [^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]
- Workstream charter: `workstreams/threat-modeling/README.md` [^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85]

[^evt-wg-security-and-privacy-file-0e2b23067e13-ece26d85]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/threat-modeling/README.md
[^evt-wg-security-and-privacy-file-a9e41c531556-11747157]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/README.md
[^evt-wg-security-and-privacy-file-bc22580e2387-ad459308]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/deliverables/DRAFT-agentic-ai-threat-modeling-gap-analysis.md
