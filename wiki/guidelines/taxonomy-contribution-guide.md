---
type: guideline
title: Taxonomy Contribution Guide
description: Authoring standards, submission policies, and pull request validation
  workflows governing term contributions to the AAIF taxonomy.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
tags:
- taxonomy
- governance
- contributions
- standards
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:17:55.230352+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview
The Taxonomy Contribution Guide establishes the authoring criteria, review lifecycle, and repository submission rules for introducing or refining terminology within the Agentic AI Foundation taxonomy.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496] Maintained by the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md), these guidelines mandate pre-submission consensus and strict structural hygiene to ensure definitions remain authoritative, deduplicated, and resilient against unvetted submissions.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]

# Architecture / Specification

## Submission Intake and Governance Policies
To curb low-quality submissions and automated pull request spam, the workstream enforces explicit intake gates before terms enter repository version control:[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]
- **Meeting-First Proposal Mandate**: Contributors must present candidate terms and secure approval during a scheduled workstream meeting before opening a pull request.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496] Pull requests submitted without prior meeting sign-off are closed without prejudice until verbal review occurs.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]
- **Single-Term Pull Request Granularity**: Pull requests must target a single term to prevent cross-domain approval bottlenecks, accelerate review cycles, and isolate editorial debate.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]
- **Cross-Domain and Universal Classification**: Terms must be classified into specialized working group domains or marked Universal when spanning multi-domain primitives.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496] Ambiguous terms (such as `agent card`) must be reviewed for commercial payment-card collisions and identity overlap.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]

## Automated Review and Screening Controls
The workstream integrates layered automated screening to assist human maintainers:[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]
- Continuous integration validation suites verify schema formatting and validate data integrity against the central taxonomy repository.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]
- Automated review bots and AI assistance layers (including GitHub Copilot reviews and evaluated tools like CodeRabbit) check PR structure against documented contribution rules.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]

# Lifecycle History
- **2026-09-28**: Workstream adopted the meeting-first proposal rule, established single-term PR limits, and reinforced CI gate requirements to eliminate automated PR slop.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]

# References
- [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)
- [Taxonomy Explorer](../resources/taxonomy-explorer.md)

[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
