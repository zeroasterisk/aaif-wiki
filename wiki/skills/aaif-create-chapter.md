---
type: skill
title: AAIF Create Chapter
description: Operational provisioning skill automating chapter asset scaffolding,
  OOXML rebranding, deck-rendered web banner generation, and four-surface chapter
  renames.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/references/rename-chapter.md
tags:
- community-events
- skills
- automation
- google-workspace
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:05:28.077088+00:00'
sources:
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
`aaif-create-chapter` is an operational agent skill responsible for provisioning, rebranding, and renaming local AAIF city chapters within Google Drive and associated community platforms [^evt-community-events-file-ec8a86dec4ad-ba23000c]. In addition to cloning and customizing chapter templates, the tooling executes four-surface in-place renames and automatically renders localized chapter web banners directly from presentation assets [^evt-community-events-file-ec8a86dec4ad-ba23000c] [^evt-community-events-pr-65].

The skill works in coordination with [Community Event Operations](community-event-operations.md) and [AAIF Sync](aaif-sync.md) to ensure Drive directory trees, relationship parts, and feed registries remain strictly synchronized without leaking template metadata [^evt-community-events-file-ec8a86dec4ad-ba23000c].

# Architecture / Specification
The chapter lifecycle tooling includes both initial template cloning (`create_chapter.py`) and in-place chapter mutation (`rename_chapter.py`), supported by automated graphical asset rendering (`render_web_banner.py`) [^evt-community-events-file-ec8a86dec4ad-ba23000c] [^evt-community-events-pr-65].

## Four-Surface Chapter Renaming
When executing an in-place chapter rename, `rename_chapter.py` enforces modifications across four distinct storage surfaces [^evt-community-events-file-ec8a86dec4ad-ba23000c]:
1. **Chapter Folder**: The root directory in Google Drive containing chapter assets.
2. **File and Subfolder Paths**: Naming conventions such as CRM spreadsheets and icon directories.
3. **OOXML Document Text**: Word, PowerPoint, and Excel body strings (`.docx`, `.pptx`, `.xlsx`).
4. **Document Properties**: Internal metadata blocks (`docProps`) storing chapter titles and labels.

To prevent broken links, Luma event platform slugs are decoupled from the display city name; slugs are only rewritten if explicit `--slug-from` and `--slug-to` arguments are supplied [^evt-community-events-file-ec8a86dec4ad-ba23000c]. OOXML relationship parts (`.rels`) strictly receive slug substitutions rather than raw city name substitutions to prevent dangling internal document targets and file corruption [^evt-community-events-file-ec8a86dec4ad-ba23000c]. All targeted string replacements are previewed before modification, and source files are snapshot to `backups/rename-<UTC>/` prior to Drive uploads [^evt-community-events-file-ec8a86dec4ad-ba23000c].

## Web Banner Rendering
Because bitmap graphics cannot be rebranded through OOXML text substitutions, `render_web_banner.py` automatically generates each chapter's `Web Banner.png` from the fourth slide of its `Banners (...)/Square Logo.pptx` presentation deck [^evt-community-events-pr-65]:
- **Render Engine**: Uses Google Slides server-side export (`slides_export.render_slide_png`) to produce a 2000x2000 raster composition [^evt-community-events-pr-65].
- **Text Validation**: Enforces that the source slide and rendered output match expected chapter naming strings prior to upload [^evt-community-events-pr-65].
- **State Checksumming**: Stamped in Drive `appProperties` with the source deck's `md5Checksum` and chapter name, allowing idempotent re-runs and triggering automatic re-renders after deck edits or chapter renames [^evt-community-events-pr-65].

# Lifecycle History
- **PR #65** merged `render_web_banner.py` and integration hooks into `create_chapter` and `rename_chapter`, resolving legacy visual brand leakage where banners retained template city text [^evt-community-events-pr-65].
- `references/rename-chapter.md` formalized the four-surface rename workflow following operational issues during the 2026-08 capital-city migrations [^evt-community-events-file-ec8a86dec4ad-ba23000c].

[^evt-community-events-file-ec8a86dec4ad-ba23000c]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-create-chapter/references/rename-chapter.md
[^evt-community-events-pr-65]: https://github.com/aaif/community-events/pull/65
