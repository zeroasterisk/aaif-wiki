---
type: skill
title: AAIF Working Group Meeting Notes
description: Procedural agent skill authoring standardized AAIF working group meeting
  notes from transcripts and attendee records.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/template.md
tags:
- skills
- governance
- working-groups
- operations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:45:59.156184+00:00'
sources:
- id: evt-working-group-chairs-file-8f3607b2d562-057d3b11
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/template.md
  author: Alex Frazer
  last_modified: '2026-10-01T20:34:02-04:00'
---

# Overview

`aaif-wg-meeting-notes` is a procedural agent skill and operational guideline maintained by the Working Group Chairs to produce consistent, auditable records of technical deliberations, decisions, and deliverables across all Agentic AI Foundation workstreams.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11] The skill structures raw transcripts, recording metadata, and chat logs into standardized markdown files stored within working group repositories.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]

Related reporting workflows include the [Working Group Reporting Template](../guidelines/working-group-reporting-template.md) and the [AAIF WG Monthly Report](../skills/aaif-wg-monthly-report.md) generation skill.

# Architecture / Specification

The standard meeting record template enforces a uniform header and section hierarchy:[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]

```markdown
# <Working Group Name>

## Meeting — YYYY-MM-DD

## Resources
- [AI Summary](link)
- [Transcript](link)
- [Recording](link)

## Topics Discussed
- Topic 1
- Topic 2

## Decisions
- Decision 1

## Deliverables
- Deliverable 1

## Action Items
| Owner | Action | Due |
|-------|--------|-----|
| Name  | Task   | Date |
```

Key structural constraints include:[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]

- **Top-Level Identity**: Must specify the formal Working Group Name as the H1 header, followed by the meeting date in ISO `YYYY-MM-DD` format.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]
- **Canonical Resources**: Standard links must be provided for AI summaries, raw transcripts, and audio/video recordings.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]
- **Structured Action Items**: A three-column markdown table strictly capturing `Owner`, `Action`, and `Due` date to preserve accountability across meetings.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]

# Lifecycle History

Standardized across foundation working groups by repository maintainers under `aaif/working-group-chairs`.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]

# References

- Meeting notes template in `aaif/working-group-chairs`.[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]

[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/template.md
