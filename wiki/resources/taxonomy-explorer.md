---
type: resource
title: Taxonomy Explorer and Term Wizard
description: Zero-backend browser application and term wizard providing interactive
  taxonomy browsing, Puter-assisted drafting with authorship provenance, and token-less
  GitHub contribution workflows.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/taxonomy/README.md
tags:
- taxonomy
- tooling
- governance
- ui
- community
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:50:30.013695+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/taxonomy/README.md
  author: Matthew Khouzam
  last_modified: '2026-10-28T16:19:04-04:00'
---

# Overview
The Taxonomy Explorer and Term Wizard is a self-contained browser application hosted within the Taxonomy and Landscape workstream repository that allows community members to explore, search, and submit vocabulary additions to the AAIF taxonomy[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad]. Implemented without servers, build steps, or credential storage, the application serves as both a public browsing interface and an interactive contribution wizard[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad].

# Architecture / Specification
The system is built as a static, local-first web asset that loads the taxonomy vocabulary directly from `taxonomy/taxonomy-data.js` into `window.AAIF_TAXONOMY` without cross-origin fetches or backend services[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad].
- **Taxonomy Browsing**: Provides keyword search, category filtering, card grid layouts, split master-detail views, and visual mindmaps for exploring existing terms[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad].
- **Token-less Web Contribution**: Integrates with GitHub's web commit interface to prefill fork branches, commit messages, and PR descriptions, enabling external pull requests without requesting or storing GitHub personal access tokens[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad]. A standalone `create-pr.sh` helper is also provided for local automated submission[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad].
- **AI Drafting and Authorship Provenance**: Incorporates a keyless Puter SDK integration offering model-agnostic term drafting constrained to valid taxonomy terms and working groups[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad]. The wizard tracks the exact ratio of human-authored versus AI-generated text and embeds that provenance into commit metadata[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad].
- **Validation Guardrails**: Automatically enforces editorial rules in the browser, preventing alias collisions with established primary terms and restricting related and contrasting term selections to valid existing vocabulary[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad].

# References
- Taxonomy Explorer README: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/taxonomy/README.md [^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad]

[^evt-ws-taxonomy-landscape-file-62f724d00262-cc94b3ad]: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/taxonomy/README.md
