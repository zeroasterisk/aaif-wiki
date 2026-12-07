---
type: skill
title: aaif-create-chapter
description: Operational provisioning and renaming skill automating local AAIF chapter
  asset cloning, OOXML rebranding, map dot positioning, and banner rendering.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/SKILL.md
tags:
- community
- operations
- skills
- provisioning
- chapters
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:35:50.893348+00:00'
sources:
- id: evt-community-events-file-d236c244f6dc-7c3a1e3a
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T13:48:31-08:00'
- id: evt-community-events-file-ec8a86dec4ad-ba23000c
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/references/rename-chapter.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T13:48:31-08:00'
- id: evt-community-events-pr-65
  resource: https://github.com/aaif/community-events/pull/65
  author: rparundekar
  last_modified: '2026-11-03T21:50:00+00:00'
---

# Overview
The `aaif-create-chapter` operational skill provisions and renames local Agentic AI Foundation (AAIF) city chapters within Google Drive by cloning the `TemplateCity` directory or executing multi-surface in-place rebrands[^evt-community-events-file-d236c244f6dc-7c3a1e3a][^evt-community-events-file-ec8a86dec4ad-ba23000c]. It governs token replacement across Office and native Google documents, repositions geographic indicator pins, and generates validated web banners while enforcing strict non-destructive tooling constraints[^evt-community-events-pr-65].

Prerequisites such as authentication and environment readiness are verified in advance using [aaif-check-setup](aaif-check-setup.md)[^evt-community-events-file-d236c244f6dc-7c3a1e3a].

# Architecture / Specification

## Tooling Constraints
All reads, edits, and writes against Google Drive resources strictly execute via the `gws` CLI driven by Python[^evt-community-events-file-d236c244f6dc-7c3a1e3a]:
- **Native Formats:** Google Docs, Sheets, and Slides are modified directly through their respective APIs.
- **Stored Office Files:** Stored `.docx`, `.pptx`, and `.xlsx` artifacts are updated via byte-level Open Packaging Conventions (OOXML) zip-part manipulation to preserve embedded fonts and unedited components.
- **Renderer Restrictions:** Desktop office suites and headless conversion tools such as LibreOffice (`soffice`) and `unoconv` are explicitly prohibited due to local font substitutions and incomplete OOXML preservation. Preview rendering must occur via Google Drive API exports or native slide image renderers (`aaif_events.slides_export.render_slide_png`).

## Token Replacement and Geocoding
During chapter creation, standard template assets (`Event Tracker.docx`, `Attendee CRM.xlsx`, and design assets under `Event Template/` and `Banners (...)`) undergo targeted token replacement[^evt-community-events-file-d236c244f6dc-7c3a1e3a]:
- `San Francisco` / `SAN FRANCISCO` maps to the new city name matching casing.
- `SF` abbreviations (`AAIF · SF`, `SF CHAPTER`, etc.) map to the full city name in uppercase or title case depending on context.
- Luma slugs (`aaif-sanfrancisco`) map to `aaif-<slug>` across text and hyperlink targets.
- Slide 5 ("THE NETWORK") of `Event Template/Slides.pptx` updates its green indicator dot and `<CITY> · TONIGHT` label to the target city's coordinates using `--lat`/`--lon` arguments or Nominatim geocoding.
- Event-specific placeholders (dates, speaker names, venue details) are preserved untouched for subsequent population by event-specific operational skills.

## Four-Surface Chapter Renaming
Renaming an existing chapter requires synchronizing four distinct surfaces via `rename_chapter.py` to prevent broken directory matching and corrupt zip relationships[^evt-community-events-file-ec8a86dec4ad-ba23000c]:
1. **Chapter Folder:** Updating the root directory name.
2. **File and Subfolder Names:** Renaming all child items containing old city tokens.
3. **OOXML Text:** Rewriting text runs inside document payloads.
4. **Document Metadata:** Updating properties within `docProps`.

To safeguard against broken external redirects, Luma slugs are never modified during a rename unless explicitly declared with `--slug-from` and `--slug-to`. Relationship files (`.rels`) only receive slug substitutions to avoid dangling internal target references. Pre-upload snapshots are preserved in `backups/rename-<UTC>/`[^evt-community-events-file-ec8a86dec4ad-ba23000c].

## Web Banner Rendering
Chapter branding includes an automated web banner generation workflow driven by `render_web_banner.py`[^evt-community-events-pr-65]:
- The 2000x2000 `Web Banner.png` is generated directly from slide 4 of the chapter's `Square Logo.pptx` deck via `slides_export.render_slide_png`.
- Pre-render guards verify that the deck slide contains the exact phrase `AAIF Community Events` alongside the chapter name.
- Upon upload, the banner file is stamped with the source presentation's `md5Checksum` and chapter name inside `appProperties`, enabling idempotent sweeps to skip current assets and re-render only upon deck edits or renames.

[^evt-community-events-file-d236c244f6dc-7c3a1e3a]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/SKILL.md
[^evt-community-events-file-ec8a86dec4ad-ba23000c]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/references/rename-chapter.md
[^evt-community-events-pr-65]: https://github.com/aaif/community-events/pull/65
