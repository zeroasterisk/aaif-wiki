---
type: guideline
title: Brand Guidelines
description: Visual identity standards, design tokens, typography rules, surface constraints,
  and OOXML style conventions governing all human-facing AAIF materials.
resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/DESIGN.md
tags:
- design
- branding
- tokens
- typography
- guidelines
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:04:45.542557+00:00'
sources:
- id: evt-community-events-file-3dc5dd454e08-bbae69b7
  resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/DESIGN.md
  author: Rahul Parundekar
  last_modified: '2026-11-01T22:38:32-08:00'
---

# Overview
The AAIF Brand Guidelines define the single source of truth for visual identity, typography, color tokens, and asset rendering across all human-facing artifacts, audit reports, and Google Drive presentations.[^evt-community-events-file-3dc5dd454e08-bbae69b7] The design system is authored in `design/aaif-design-system.html` and extracted to CSS custom properties via automated CI tooling.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

# Architecture / Specification
The system mandates specific constraints to maintain structural consistency and prevent visual drift:[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Color and Surfaces**: The primary accent is black (`--accent: var(--ink)`).[^evt-community-events-file-3dc5dd454e08-bbae69b7] Spectrum hues (`--spec-1` through `--spec-10`, with coral as `--spec-8`) serve as contextual accents within specific surfaces, never as primary brand colors.[^evt-community-events-file-3dc5dd454e08-bbae69b7] The system specifies two fixed surfaces—white editorial and black plate—without dynamic dark mode or `prefers-color-scheme` adaptation.[^evt-community-events-file-3dc5dd454e08-bbae69b7] Page grounds use `--paper`, tinted panels use `--paper-3`, and `--paper-2` is restricted to occasional section banding.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Typography**: Standardized exclusively on Instrument Sans (weights 400, 500, 600, 700) for all display and UI text.[^evt-community-events-file-3dc5dd454e08-bbae69b7] Monospace stacks are restricted to eyebrows and metadata.[^evt-community-events-file-3dc5dd454e08-bbae69b7] Headings use weight 500 with `-0.02em` tracking and 1.05–1.15 line-height, with h5/h6 scaled at weight 600.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Component Geometry**: Layouts are flat without drop shadows, using 1px hairlines and inset strokes for depth.[^evt-community-events-file-3dc5dd454e08-bbae69b7] Cards, tables, and chips remain square (`border-radius: 0`), reserving rounded pill geometry exclusively for interactive buttons and count badges.[^evt-community-events-file-3dc5dd454e08-bbae69b7]
- **Brand Mark and Motifs**: Official SVG lockups in `assets/` must be used verbatim without redrawing.[^evt-community-events-file-3dc5dd454e08-bbae69b7] The agent motif (composed of the mark's primitive shapes) is reserved for empty states, loading screens, and graphic dividers, but is strictly prohibited from governance, board, audit, or press materials.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

# Lifecycle History
- Defined in the authoritative design specification `DESIGN.md` in `aaif/community-events`.[^evt-community-events-file-3dc5dd454e08-bbae69b7]

[^evt-community-events-file-3dc5dd454e08-bbae69b7]: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/DESIGN.md
