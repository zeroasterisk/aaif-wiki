---
type: skill
title: AAIF Working Group Meeting Notes Skill
description: Procedural agent skill authoring standardized AAIF working group meeting
  notes from transcripts and AI summaries under strict provenance and formatting rules.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/SKILL.md
tags:
- skills
- working-groups
- governance
- meeting-notes
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:46:30.463637+00:00'
sources:
- id: evt-working-group-chairs-file-fc8df0f0524f-110370cf
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/SKILL.md
  author: Alex Frazer
  last_modified: '2026-10-01T20:34:02-04:00'
---

# Overview

The AAIF Working Group Meeting Notes skill (`aaif-wg-meeting-notes`) is a procedural agent skill designed to synthesize and standardize meeting records for AAIF working group chairs [^evt-working-group-chairs-file-fc8df0f0524f-110370cf]. It ingests raw meeting artifacts—specifically AI-generated summaries, audio or video recording links, and transcripts—and formats them according to the standardized chair template [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].

To ensure auditability and factual accuracy, the skill operates with model invocation disabled (`disable-model-invocation: true`), enforcing deterministic script-like transformation rather than autonomous delegation [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].

# Architecture / Specification

## Input Schema and Validation

The skill mandates several required fields prior to processing [^evt-working-group-chairs-file-fc8df0f0524f-110370cf]:
- **Working group name**: Full official working group identifier (for example, Security and Privacy Working Group).
- **Meeting date**: Formatted strictly as ISO `YYYY-MM-DD`.
- **Artifact links**: URLs pointing to AI summary, transcript, and session recording.
- **Source text**: Unabridged transcript and AI-generated summary content.

## Transformation and Verification Rules

Execution is bound by strict invariant rules [^evt-working-group-chairs-file-fc8df0f0524f-110370cf]:
- **Transcript primacy**: When an AI-generated summary and the raw transcript conflict, the transcript is treated as ground truth [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Consensus verification for decisions**: A statement may only be classified under Decisions if the transcript demonstrates active consensus during the session [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Deliverable vs. Action Item separation**: Tangible work products (specifications, reports, architectural documents) are recorded as Deliverables, whereas individual operational tasks are marked as Action Items [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Prohibition on invented metadata**: Action item owners and due dates must never be hallucinated; unstated attributes default to `TBD` [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Empty section handling**: Vacant sections must be explicitly recorded as `- None` to prevent ambiguous omissions [^evt-working-group-chairs-file-fc8df0f0524f-110370cf].

## Related Concepts

- [Working Group Reporting Template](../guidelines/working-group-reporting-template.md)
- [Taxonomy & Landscape Meeting Notes](../guidelines/taxonomy-landscape-meeting-notes.md)
- [Working Group Monthly Report Skill](aaif-wg-monthly-report.md)

[^evt-working-group-chairs-file-fc8df0f0524f-110370cf]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/SKILL.md
