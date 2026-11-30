---
type: guideline
title: Brand Guidelines
description: Visual identity standards, design tokens, typography specifications,
  logo asset inventories, and brand preservation rules for the foundation.
resource: https://github.com/aaif/community-events/pull/41
tags:
- brand
- design
- guidelines
- visual-identity
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:15:44.982622+00:00'
sources:
- id: evt-community-events-pr-41
  resource: https://github.com/aaif/community-events/pull/41
  author: Suryals
  last_modified: '2026-10-07T19:22:24+00:00'
---

# Overview

The AAIF Brand Guidelines define visual identity requirements, typography specifications, design tokens, and official vector assets across all foundation and chapter media [^evt-community-events-pr-41].

# Architecture / Specification

## Brand Assets and Source of Truth

Official visual assets reside in the canonical `assets/` directory and are cataloged within the primary source-of-truth specification (`DESIGN.md`) [^evt-community-events-pr-41]:

- **Asset Cataloging**: Design files and vector logos are explicitly routed in the primary design table to ensure automated agents and human contributors locate authoritative SVGs without deep-file scans [^evt-community-events-pr-41].
- **Full Lockup Reference**: The file named `aaif-mark.svg` serves as the complete foundation lockup despite its abbreviated filename [^evt-community-events-pr-41].
- **Mark Preservation Rule**: Contributors and automated workflows must never redraw, approximate, or synthesize the AAIF mark from screenshots or raster images; all implementations must reference the official SVG source files directly [^evt-community-events-pr-41].

# Lifecycle History

- Surfaced official logo SVGs into the top-level design system table and added an explicit rule prohibiting manual redraws of the AAIF mark [^evt-community-events-pr-41].

[^evt-community-events-pr-41]: https://github.com/aaif/community-events/pull/41
