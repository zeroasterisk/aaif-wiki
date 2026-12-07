---
type: skill
title: AAIF WG Meeting Notes Skill
description: Procedural agent skill compiling AAIF working group meeting notes from
  transcripts and AI summaries into a standardized markdown schema.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/template.md
tags:
- skills
- working-groups
- governance
- templates
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:12:58.612161+00:00'
sources:
- id: evt-working-group-chairs-file-8f3607b2d562-057d3b11
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/template.md
  author: Alex Frazer
  last_modified: '2026-10-01T20:34:02-04:00'
- id: evt-working-group-chairs-file-fc8df0f0524f-110370cf
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/SKILL.md
  author: Alex Frazer
  last_modified: '2026-10-01T20:34:02-04:00'
---

# Overview

The `aaif-wg-meeting-notes` skill is a procedural automation skill that standardizes working group meeting notes by transforming raw AI summaries, meeting transcripts, and recording links into the canonical Agentic AI Foundation (AAIF) chair template[^evt-working-group-chairs-file-fc8df0f0524f-110370cf]. Maintained within the working group chairs repository, the skill enforces structural heading consistency, guards against fabricated decisions or action item metadata, and resolves discrepancies by treating verbatim meeting transcripts as authoritative over AI summaries[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].

The skill operates in coordination with reporting structures such as [Taxonomy Landscape Meeting Notes Guidelines](../guidelines/taxonomy-landscape-meeting-notes.md) and provides source artifacts consumed by [AAIF WG Monthly Report](../skills/aaif-wg-monthly-report.md).

# Architecture / Specification

The skill is configured with `disable-model-invocation: true`, mandating direct procedural guidance during user or chair interactions[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].

## Input Requirements

Before generating notes, the skill requires five input fields and prompts the user for any missing data[^evt-working-group-chairs-file-fc8df0f0524f-110370cf]:
- **Working Group Name**: Full formal working group title (e.g., "Security and Privacy Working Group").
- **Meeting Date**: The date formatted as `YYYY-MM-DD`. If only the month and day are provided, the year must be inferred from the transcript or requested from the user.
- **Resource Links**: Explicit URLs for the AI summary, verbatim transcript, and recording.
- **AI Summary Text**: The text of the AI-generated summary.
- **Transcript Text**: The complete verbatim or near-verbatim transcript.

## Procedural Rules and Invariants

The skill executes under strict behavioral constraints to maintain factual integrity[^evt-working-group-chairs-file-fc8df0f0524f-110370cf]:
- **Heading and Ordering Fidelity**: Heading structure and order from `template.md` must be preserved exactly, replacing `<Working Group Name>` with the group's full name[^evt-working-group-chairs-file-8f3607b2d562-057d3b11].
- **Transcript Precedence**: When the AI summary and the transcript conflict, the transcript takes precedence[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Consensus Bound**: Topics may only be listed under Decisions if the working group explicitly reached agreement during the call[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Deliverables vs. Action Items**: Deliverables are bounded artifacts produced by the group (documents, specifications, reports), whereas Action Items are individual tasks[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Hallucination Prevention**: Action item owners and due dates must never be assumed or fabricated; unstated values default to `TBD`[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].
- **Empty Sections**: If a section lacks content, it must be populated with `- None` rather than omitted[^evt-working-group-chairs-file-fc8df0f0524f-110370cf].

## Output Schema

The skill formats outputs to match the chair meeting template[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]:
- `# <Working Group Name>`
- `## Meeting — YYYY-MM-DD`
- `## Resources` (links for AI Summary, Transcript, and Recording)
- `## Topics Discussed`
- `## Decisions`
- `## Deliverables`
- `## Action Items` (Markdown table with columns `Owner`, `Action`, and `Due`)

[^evt-working-group-chairs-file-8f3607b2d562-057d3b11]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/template.md
[^evt-working-group-chairs-file-fc8df0f0524f-110370cf]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-meeting-notes/SKILL.md
