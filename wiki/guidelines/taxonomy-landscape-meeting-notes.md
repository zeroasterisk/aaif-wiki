---
type: guideline
title: Taxonomy and Landscape Meeting Notes Guideline
description: Standardized Markdown schema, section hierarchy, and action item tracking
  requirements for Taxonomy and Landscape Workstream meeting notes.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/meeting-notes/TEMPLATES.md
tags:
- aaif
- taxonomy
- landscape
- guidelines
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:38:36.950160+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-32390fa5133a-785f207f
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/meeting-notes/TEMPLATES.md
  author: mindpower
  last_modified: '2026-06-30T06:18:34-07:00'
---

# Overview
The Taxonomy and Landscape Meeting Notes Guideline defines the required Markdown document schema, section headers, and tabular tracking format for recording official proceedings of the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)[^evt-ws-taxonomy-landscape-file-32390fa5133a-785f207f]. Adherence ensures consistent indexing across meeting archives and automated provenance ingestion.

# Architecture / Specification
Meeting note records must be stored as chronological Markdown files (e.g., `YYYY-MM-DD.md`) adhering to the canonical structure[^evt-ws-taxonomy-landscape-file-32390fa5133a-785f207f]:

## Required Document Structure
1. **Document Header**: Top-level header `# Taxonomy and Landscape Workstream` followed by secondary date header `## Meeting — YYYY-MM-DD`.
2. **Resources**: Secondary section `## Resources` containing references to external artifacts, including recorded platform meeting summaries (e.g., Zoom LFX AI Summary links).
3. **Topics Discussed**: Bulleted list capturing substantive discussions, cross-group sync points, and architectural debates.
4. **Decisions**: Explicit bulleted records of procedural, architectural, or charter decisions ratified during the meeting.
5. **Deliverables**: Explicit enumerated deliverables produced or status notes (e.g., `None.`).
6. **Action Items Table**: Mandatory three-column Markdown table structured with headers:
   - `Owner`: Individual or collective entity assigned to the task.
   - `Action`: Specific operational, editorial, or technical assignment.
   - `Due`: Expected completion date or milestone marker (e.g., `TBD`).

[^evt-ws-taxonomy-landscape-file-32390fa5133a-785f207f]: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/meeting-notes/TEMPLATES.md
