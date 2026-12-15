---
type: guideline
title: Brand Guidelines
description: Visual identity standards, design tokens, asset inventories, logo usage
  rules, and automated rendering policies across AAIF digital and physical touchpoints.
resource: https://github.com/aaif/community-events/pull/41
tags:
- brand
- design
- guidelines
- assets
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:36:22.355077+00:00'
sources:
- id: evt-community-events-pr-41
  resource: https://github.com/aaif/community-events/pull/41
  author: Suryals
  last_modified: '2026-10-07T19:22:24+00:00'
---

# Overview
The AAIF Brand Guidelines govern the visual identity, design tokens, typographic hierarchy, and asset usage rules across all Agentic AI Foundation initiatives.[^evt-community-events-pr-41] These standards provide canonical specifications for human designers and autonomous agents generating digital media, presentation decks, and community event collateral.

# Asset Inventory and Logo Usage
All implementations must ingest canonical vector brand marks directly from the designated repository assets inventory rather than recreating or synthesizing brand graphics:[^evt-community-events-pr-41]

- **Canonical Asset Inventory**: Official vector assets are cataloged in the top-level design specification and stored within `assets/`. Sourcing brand marks from outside this inventory or deriving them from raster imagery is strictly prohibited.
- **Prohibition on Mark Redrawing**: Automated tools and autonomous agents must never attempt to redraw, approximate, or synthesize the AAIF logo mark from screenshots or external media.[^evt-community-events-pr-41] Agents must resolve canonical SVG files directly from the asset table in one hop.
- **Lockup Disambiguation**: The vector file `aaif-mark.svg` serves as the complete, full horizontal/vertical lockup despite its filename designation, ensuring consistent brand presence across community collateral.[^evt-community-events-pr-41]

# Design System Alignment
The visual identity coordinates design tokens, color palettes, and typography to maintain uniform presentation across community event platforms, slides, and documentation portals.[^evt-community-events-pr-41]

[^evt-community-events-pr-41]: https://github.com/aaif/community-events/pull/41
