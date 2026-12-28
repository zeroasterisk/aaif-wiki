---
type: skill
title: AAIF Create Chapter Skill
description: Operational agent skill provisioning regional AAIF city chapters by cloning
  template assets, rebranding Google Workspace and Office documents, and updating
  network presentation maps.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/SKILL.md
tags:
- skills
- community-events
- google-workspace
- chapter-operations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:07:29.881334+00:00'
sources:
- id: evt-community-events-file-d236c244f6dc-7c3a1e3a
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T13:48:31-08:00'
---

# Overview
The `aaif-create-chapter` skill is an operational automation procedure that provisions new regional Agentic AI Foundation city chapters within Google Drive by cloning the canonical `TemplateCity` directory and rebranding all contained artifacts [^evt-community-events-file-d236c244f6dc-7c3a1e3a]. The skill handles document rewriting across Google Workspace and Microsoft Office formats, verifies template integrity, and updates geographic map presentation coordinates [^evt-community-events-file-d236c244f6dc-7c3a1e3a].

Operational verification and tooling configuration are validated prior to execution through [aaif-check-setup](../skills/aaif-check-setup.md) as part of the broader [community-event-operations](../skills/community-event-operations.md) suite [^evt-community-events-file-d236c244f6dc-7c3a1e3a].

# Architecture / Specification

## Tooling and Format Invariants
- **Runtime Tooling**: Execution strictly relies on the `gws` command-line interface driven by Python scripts. Direct local office suite execution (such as LibreOffice or `soffice`) is strictly forbidden to prevent font substitution, layout distortion, and OOXML metadata corruption [^evt-community-events-file-d236c244f6dc-7c3a1e3a].
- **Format Preservation**: Native Google Workspace documents (`application/vnd.google-apps.*`) are modified via the Google Docs, Sheets, and Slides APIs. Stored Office files (`.docx`, `.pptx`, `.xlsx`) undergo direct byte-level Open Packaging Conventions (OOXML) zip component surgery to ensure embedded brand fonts and untouched XML parts are preserved intact [^evt-community-events-file-d236c244f6dc-7c3a1e3a].
- **Visual Verification**: Artifact inspection bypasses local desktop renderers by utilizing API-driven rendering—converting Google Docs to PDF exports or Slides to PNG captures via cloud APIs before discarding transient copies [^evt-community-events-file-d236c244f6dc-7c3a1e3a].

## Token Replacement Matrix
During chapter cloning, only chapter-identity tokens are replaced while per-event template placeholders (such as dates, speaker names, and venue coordinates) remain untouched [^evt-community-events-file-d236c244f6dc-7c3a1e3a]:
- `San Francisco` / `SAN FRANCISCO` maps to the new city name, maintaining exact case [^evt-community-events-file-d236c244f6dc-7c3a1e3a].
- `SF` abbreviations (`AAIF · SF`, `SF CHAPTER`, `Attendee CRM`) expand to the full target city name in either uppercase or title case depending on context [^evt-community-events-file-d236c244f6dc-7c3a1e3a].
- `aaif-sanfrancisco` Luma slugs and hyperlinks map to `aaif-<slug>` [^evt-community-events-file-d236c244f6dc-7c3a1e3a].
- File and folder filenames containing template tokens are renamed identically [^evt-community-events-file-d236c244f6dc-7c3a1e3a].

## Geographic Map Relocation
The skill repositions the green network indicator dot and its `<CITY> · TONIGHT` slide label on slide 5 ("THE NETWORK") of `Event Template/Slides.pptx` [^evt-community-events-file-d236c244f6dc-7c3a1e3a]. Target coordinates are determined either via explicit `--lat`/`--lon` arguments or through keyless Nominatim geocoding; unresolved coordinates trigger a non-fatal warning leaving the position parked at San Francisco [^evt-community-events-file-d236c244f6dc-7c3a1e3a].

[^evt-community-events-file-d236c244f6dc-7c3a1e3a]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/SKILL.md
