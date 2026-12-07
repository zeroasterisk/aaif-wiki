---
type: resource
title: Taxonomy Explorer
description: Zero-backend browser dashboard and validation toolchain for navigating
  and editing AAIF taxonomy terms via JSON serialization.
resource: https://github.com/aaif/ws-taxonomy-landscape/issues/114
tags:
- tooling
- taxonomy
- explorer
- validation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:46:43.453972+00:00'
sources:
- id: evt-ws-taxonomy-landscape-issue-114
  resource: https://github.com/aaif/ws-taxonomy-landscape/issues/114
  author: aksharprabhudesai
  last_modified: '2026-12-02T22:18:11+00:00'
- id: evt-ws-taxonomy-landscape-pr-115
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/115
  author: aksharprabhudesai
  last_modified: '2026-12-03T00:53:01+00:00'
---

# Overview

The Taxonomy Explorer is a zero-backend, browser-based exploration and contribution interface for navigating, validating, and submitting AAIF taxonomy definitions [^evt-ws-taxonomy-landscape-issue-114, ^evt-ws-taxonomy-landscape-pr-115]. The tooling provides searchable term views, category filters, and an interactive Term Wizard facilitating term additions and modifications directly against repository data files [^evt-ws-taxonomy-landscape-issue-114, ^evt-ws-taxonomy-landscape-pr-115].

Following the migration to `taxonomy/taxonomy.json`, the Term Wizard loads taxonomy definitions via dynamic fetch requests, ensuring real-time term autocomplete, alias collision checks, and cross-reference validation against canonical terms [^evt-ws-taxonomy-landscape-issue-114, ^evt-ws-taxonomy-landscape-pr-115].

# Architecture / Specification

Taxonomy Explorer comprises several modular components:

- **Client Runtime**: Standalone HTML and JavaScript application running client-side without dedicated server infrastructure, querying static JSON definitions [^evt-ws-taxonomy-landscape-pr-115].
- **Term Wizard (`taxonomy/wizard.js`)**: Interactive intake form supporting term creation and editing with automated validation against the taxonomy schema, preserving casing, categories, and broader terms during edits [^evt-ws-taxonomy-landscape-pr-115].
- **PR Generation & Splicing**: Utilities generating automated shell scripts (`create-pr.sh`) and GitHub web editor URLs targeting `taxonomy/taxonomy.json` directly [^evt-ws-taxonomy-landscape-pr-115].
- **Static Schema Validation**: Pre-commit validation scripts (`tools/validate-taxonomy.mjs`) ensuring term JSON adheres to structural invariants and referencing constraints [^evt-ws-taxonomy-landscape-pr-115].

# Lifecycle History

Originally relying on global JavaScript objects (`window.AAIF_TAXONOMY`) in `taxonomy/taxonomy-data.js`, the explorer was transitioned in Issue #114 and PR #115 to load and serialize `taxonomy/taxonomy.json` directly, resolving autocomplete failures and broken contribution workflows [^evt-ws-taxonomy-landscape-issue-114, ^evt-ws-taxonomy-landscape-pr-115].

# References

- [../working-groups/taxonomy-and-landscape.md](../working-groups/taxonomy-and-landscape.md)
- [../guidelines/taxonomy-contribution-guide.md](../guidelines/taxonomy-contribution-guide.md)

[^evt-ws-taxonomy-landscape-pr-115]: https://github.com/aaif/ws-taxonomy-landscape/pull/115
