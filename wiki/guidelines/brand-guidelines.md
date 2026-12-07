---
type: guideline
title: AAIF Brand and Design System Guidelines
description: Visual identity standards, design tokens, typography specifications,
  logo asset inventories, and surface rules governing AAIF properties and reporting
  outputs.
resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/DESIGN.md
tags:
- brand
- design-system
- tokens
- typography
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:35:24.803627+00:00'
sources:
- id: evt-community-events-file-3dc5dd454e08-bbae69b7
  resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/DESIGN.md
  author: Rahul Parundekar
  last_modified: '2026-11-01T22:38:32-08:00'
---

# Overview
The Agentic AI Foundation (AAIF) visual design system defines the official visual identity, design tokens, typography, and layout rules across foundation web properties, generated reports, and community assets.[^evt-community-events-file-3dc5dd454e08-bbae69b7] Enforced via automated token extraction and continuous integration checks, the system establishes a flat editorial aesthetic grounded in black-and-white contrast, hairline borders, and strict surface containment without drop shadows or dark mode toggles.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

# Architecture / Specification

## Source of Truth and Pipeline
The canonical source of truth for the AAIF design language is packaged in `design/aaif-design-system.html`, which bundles tokens, component specifications, one-pager layouts, and the agent motif.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Token Extraction**: The `:root` CSS block is extracted to `design/aaif-tokens.css` using `scripts/extract_design_tokens.py` and prepended verbatim into reporting engines. Direct manual edits to `aaif-tokens.css` are prohibited, and CI enforces freshness with `--check` flags.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Logomarks**: Official vector assets reside in `assets/` and must never be redrawn: `assets/aaif-mark.svg` (full lockup), `assets/aaif-mark-square.svg` (isolated mark for headers, avatars, and favicons), and `assets/aaif-logo-white.svg` (reversed mark for black plates). Only fill recoloring is permitted.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

## Color Palettes and Surface Hierarchy
- **Black Primary Accent**: The primary action accent is pure black (`--accent: var(--ink)`). Colored spectrum hues (`--spec-1` through `--spec-10`) provide accents within individual surfaces, with coral (`--spec-8`) strictly treated as a surface accent rather than an organizational brand color.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Surface Containment**: The system defines two distinct, designer-chosen surfaces: white editorial pages and black plates. Dynamic `prefers-color-scheme` dark mode is explicitly barred. The page ground is white (`--paper`), warm off-white (`--paper-2`) is restricted to section banding, and tinted panels use `--paper-3`.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

## Typography and Geometry
- **Single Typeface**: Instrument Sans (OFL) in weights 400, 500, 600, and 700 serves as the single typeface for both display and interface copy. A system monospace stack is reserved exclusively for metadata, labels, and eyebrows; it is never used for body text.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Heading Styles**: Headings use weight 500, line heights between 1.05 and 1.15, and tracking set to `-0.02em`. Bold headings are prohibited, except for h5 and h6 elements styled at weight 600.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Flat Elevation**: Drop shadows are entirely absent. Structural depth is expressed using 1px hairlines, surface tint transitions, and inset strokes. Visual cards, data tables, metrics, and chips enforce sharp corners (`border-radius: 0`). Rounded corner radii (`--radius-pill`) are restricted exclusively to genuine button pills, badges, and counter indicators.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Agent Motif Restriction**: The stylized agent motif constructed from mark primitives is approved only for empty states, loaders, event collateral, and section dividers. Its application to governance, board, regulatory, or audit reports is strictly forbidden.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

# References
- `../skills/aaif-brand-guidelines.md`
- `../guidelines/blog-guidelines.md`

[^evt-community-events-file-3dc5dd454e08-bbae69b7]: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/DESIGN.md
