---
type: guideline
title: Brand Guidelines
description: Visual identity standards, design tokens, typography rules, surface constraints,
  and official asset inventories governing Foundation collateral.
resource: https://github.com/aaif/community-events/pull/41
tags:
- brand
- design
- governance
- visual-identity
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:50:31.568815+00:00'
sources:
- id: evt-community-events-pr-41
  resource: https://github.com/aaif/community-events/pull/41
  author: Suryals
  last_modified: '2026-10-07T19:22:24+00:00'
---

# Overview
The Brand Guidelines define visual identity requirements, typography standards, color tokens, and asset usage rules for the Agentic AI Foundation. These standards ensure consistent, accessible presentation across documentation portals, community chapter estates, presentation decks, and social media channels.

# Architecture / Specification

## Official Vector Assets
Canonical brand assets are maintained in designated repository `assets/` directories and must be referenced directly rather than regenerated or redrawn [^evt-community-events-pr-41]:

- `aaif-mark.svg`: The full official brand lockup combining the symbol and logotype (named `aaif-mark.svg` for historical compatibility).
- `aaif-symbol.svg`: The standalone graphical mark for compact surfaces, chapter badges, and square profile icons.
- `aaif-monogram.svg`: Simplified typographic mark for low-resolution or small-footprint embeds.

## Invariable Rules
- **Never Redraw the Mark**: Agents, automated workflows, and contributors must never redraw or trace the AAIF mark from screenshots, raster previews, or third-party sites [^evt-community-events-pr-41]. Always pull directly from verified vector sources.
- **Contrast Ratios**: Core palette combinations must satisfy WCAG AA contrast compliance across dark and light presentation surfaces.
- **Typography**: Primary headings and display type adhere to foundation font tokens documented in `DESIGN.md`.

# Lifecycle History
Maintained as an operational standard across foundation repositories. Updated in August 2026 to add explicit inventory pointers in design documentation and mandate direct vector asset consumption to prevent AI agents from redrawing the mark [^evt-community-events-pr-41].

[^evt-community-events-pr-41]: https://github.com/aaif/community-events/pull/41
