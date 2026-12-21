---
type: resource
title: Taxonomy Explorer
description: Client-side web portal and term wizard facilitating interactive browsing,
  validation, and pull-request generation for AAIF taxonomy terms.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/115
tags:
- tooling
- taxonomy
- automation
- github-actions
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:17:25.084434+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-115
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/115
  author: aksharprabhudesai
  last_modified: '2026-12-03T00:53:01+00:00'
---

# Overview

The Taxonomy Explorer is a client-side portal and term wizard maintained by the Taxonomy and Landscape Workstream to support public exploration and community contribution of standardized agentic AI terminology. It provides interactive term lookup, category filtering, relationship navigation, and pull-request generation for new or revised taxonomy terms.

# Architecture / Specification

The portal executes entirely client-side. The Term Wizard loads canonical taxonomy entries directly from `taxonomy/taxonomy.json` via HTTP fetch, eliminating legacy reliance on global window variables from deprecated static JavaScript files[^evt-ws-taxonomy-landscape-pr-115]. Contributions and updates are serialized as schema-compliant JSON, preserving canonical casing, category assignments, and broader term references while enforcing alias collision and relationship validation prior to pull-request generation[^evt-ws-taxonomy-landscape-pr-115].

# Lifecycle History

Originally built against static script files, the explorer data integration was migrated in PR #115 to load and splice `taxonomy.json` directly, aligning the Term Wizard with automated CI validation tooling[^evt-ws-taxonomy-landscape-pr-115].

[^evt-ws-taxonomy-landscape-pr-115]: https://github.com/aaif/ws-taxonomy-landscape/pull/115
