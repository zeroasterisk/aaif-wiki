---
type: skill
title: AAIF Create Chapter Skill
description: Operational provisioning skill that spins up new AAIF city chapters by
  cloning template Drive assets, executing token rebrands, and geolocating event deck
  map coordinates.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-create-chapter/SKILL.md
tags:
- community
- operations
- skills
- provisioning
- google-drive
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:43:06.472895+00:00'
sources:
- id: evt-community-events-file-d236c244f6dc-0c36b708
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-create-chapter/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
---

# Overview
The `aaif-create-chapter` skill provisions new regional Agentic AI Foundation city chapters by cloning the canonical `TemplateCity` directory within the Foundation's Google Drive and rebranding standard chapter assets [^evt-community-events-file-d236c244f6dc-0c36b708]. It orchestrates template document cloning, tokenized text replacements across Office documents, and geospatial repositioning of network map markers.

Prerequisite validation is performed via [aaif-check-setup](../skills/aaif-check-setup.md) to ensure authenticated Google Workspace (`gws`) CLI access prior to executing modifications [^evt-community-events-file-d236c244f6dc-0c36b708].

# Architecture / Specification

## Tooling and Rendering Constraints
The provisioning engine strictly mandates the `gws` CLI driven by Python for all Google Drive interactions [^evt-community-events-file-d236c244f6dc-0c36b708]:
- **Native Drive Assets**: Files matching `application/vnd.google-apps.*` must be altered directly via Google Docs, Sheets, or Slides APIs [^evt-community-events-file-d236c244f6dc-0c36b708].
- **OOXML Assets**: Stored Office formats (`.docx`, `.pptx`, `.xlsx`) are updated via direct byte-level OOXML zip manipulation to preserve embedded fonts and untouched parts [^evt-community-events-file-d236c244f6dc-0c36b708].
- **Strict Prohibition on Headless Office Tools**: Third-party conversion suites such as LibreOffice (`soffice`) and `unoconv` are strictly forbidden for editing, conversion, or preview rendering because they substitute local system fonts for brand typography and drop unhandled OOXML elements [^evt-community-events-file-d236c244f6dc-0c36b708]. Previews must be generated via API slide renders or Drive PDF export workflows [^evt-community-events-file-d236c244f6dc-0c36b708].

## Asset Rebranding and Map Coordinate Repositioning
The provisioning process performs targeted replacements without altering localized event placeholders (e.g., dates, speakers, venue details) [^evt-community-events-file-d236c244f6dc-0c36b708]:
1. **City Identifiers**: Maps `San Francisco` to the new city name, matching casing rules across prose and all-caps headings [^evt-community-events-file-d236c244f6dc-0c36b708].
2. **Abbreviation Normalization**: Replaces `SF` abbreviations with the full target city name in title case or uppercase contexts [^evt-community-events-file-d236c244f6dc-0c36b708].
3. **Platform Slugs**: Transforms `aaif-sanfrancisco` Luma slugs and outbound hyperlinks into normalized target slugs (`aaif-<slug>`) [^evt-community-events-file-d236c244f6dc-0c36b708].
4. **Slide Deck Map Repositioning**: Repositions the green indicator dot and `<CITY> · TONIGHT` marker on slide 5 ("THE NETWORK") of `Event Template/Slides.pptx` [^evt-community-events-file-d236c244f6dc-0c36b708]. Target coordinates are extracted from explicit `--lat`/`--lon` arguments or via Nominatim geocoding; if resolution fails, the marker defaults to San Francisco with an explicit warning [^evt-community-events-file-d236c244f6dc-0c36b708].

## Execution Flags
The skill accepts arguments including `--slug <lumaslug>`, `--lat <deg>`, `--lon <deg>`, `--write` (to execute mutations), `--resume` (to recover interrupted cloning jobs), and `--repair-existing` [^evt-community-events-file-d236c244f6dc-0c36b708].

# References
- [Community Event Operations](../skills/community-event-operations.md)
- [AAIF Check Setup Skill](../skills/aaif-check-setup.md)

[^evt-community-events-file-d236c244f6dc-0c36b708]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-create-chapter/SKILL.md
