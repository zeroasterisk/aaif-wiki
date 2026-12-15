---
type: working-group
title: Security and Privacy Working Group
description: AAIF technical working group establishing threat models, runtime governance
  architectures, security best practice rules, and harness control surface specifications.
resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/README.md
tags:
- security
- privacy
- governance
- working-group
- aaif
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:05:12.735234+00:00'
sources:
- id: evt-wg-security-and-privacy-file-b33563055168-e0253563
  resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/README.md
  author: Alex Frazer
  last_modified: '2026-12-09T09:00:52-05:00'
- id: evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217
  resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/2026-11-30.md
  author: Alex Frazer
  last_modified: '2026-12-09T09:00:52-05:00'
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10
  resource: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-12-09T09:00:52-05:00'
---

# Overview
The Security and Privacy Working Group advances the Agentic AI Foundation's mission by establishing security and privacy as a shared discipline across the agentic ecosystem [^evt-wg-security-and-privacy-file-b33563055168-e0253563]. The group produces open threat models, taxonomies, runtime design patterns, and defensive architectural specifications that infrastructure providers, consumers, and peer working groups can adopt to enforce trustworthy agent operations [^evt-wg-security-and-privacy-file-b33563055168-e0253563].

# Governance and Operations
The working group is led by Chair Alex Frazer (Runlayer) and Co-Chair Junjie Bu (Google), appointed by Platinum and Gold members for a term spanning March 1, 2026 through January 31, 2027 [^evt-wg-security-and-privacy-file-b33563055168-e0253563].

To facilitate global participation across time zones, the working group maintains an alternating two-meeting operational cadence [^evt-wg-security-and-privacy-file-b33563055168-e0253563]:
- **Primary Meeting**: Biweekly on Tuesdays at 10:00 AM PT [^evt-wg-security-and-privacy-file-b33563055168-e0253563].
- **APAC Meeting**: Biweekly on Mondays at 9:00 PM ET, catering to Asia-Pacific working hours [^evt-wg-security-and-privacy-file-b33563055168-e0253563]. Working group leadership is actively piloting a consolidated cross-working-group APAC meeting format to coordinate regional participation [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].

# Deliverables and Workstreams
The working group oversees several foundational workstreams and deliverables:
- **Control Surfaces for Agentic Harnesses**: Interoperability specification standardizing lifecycle hooks and authorization checkpoints across execution environments ([Control Surfaces for Agentic Harnesses](../standards/control-surfaces-for-agentic-harnesses.md)) [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].
- **Security Best Practices Guide**: Practitioner security guidance covering credential confinement, prompt injection mitigation, and static/dynamic compiler analysis verification rules [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].
- **Threat Modeling Gap Analysis**: Comparative framework evaluating agentic attack vectors against classical AI security models [^evt-wg-security-and-privacy-file-b33563055168-e0253563].
- **Design Patterns Catalog**: Architectural security patterns, including [approval-checkpoint](../patterns/approval-checkpoint.md), [attested-isolated-runtime](../patterns/attested-isolated-runtime.md), and [kill-switch](../patterns/kill-switch.md) [^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10].
- **Cross-WG Security Review Checklist**: Intake checklist and standards mapping framework assessing boundary enforcement and cross-domain authority delegations [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].

# Lifecycle History
The working group charter was officially approved in May 2026 [^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]. In late November 2026, the working group formally assumed ownership of the harness control surface specification deliverable (PR #45) following review by the proposed Agent Harness group [^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217].

[^evt-wg-security-and-privacy-file-a2a240eb72d3-9b237217]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/2026-11-30.md
[^evt-wg-security-and-privacy-file-b33563055168-e0253563]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/README.md
[^evt-wg-security-and-privacy-file-d7a6875f36a3-b6329a10]: https://github.com/aaif/wg-security-and-privacy/blob/1fbb291af7a81db85b89983b70e11224c0f8dc0c/meeting-notes/README.md
