---
type: resource
title: Agentic AI Landscape
description: Interactive ecosystem map, categorical visualization framework, and automated
  data validation pipeline tracking agent runtimes, protocols, and control planes.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/27
tags:
- landscape
- ecosystem
- taxonomy
- ci-validation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:43:34.564863+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-27
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/27
  author: thc1006
  last_modified: '2026-10-12T03:30:56+00:00'
- id: evt-ws-taxonomy-landscape-pr-28
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/28
  author: thc1006
  last_modified: '2026-10-12T03:30:59+00:00'
---

# Overview

The Agentic AI Landscape is an interactive reference catalog and visualization framework published by the Taxonomy and Landscape workstream to track frameworks, runtimes, protocols, and developer tools across the agentic AI ecosystem[^evt-ws-taxonomy-landscape-pr-27]. It classifies both third-party and Foundation-hosted initiatives into standard taxonomy categories using structured YAML metadata validated through continuous integration pipelines[^evt-ws-taxonomy-landscape-pr-28].

# Architecture / Specification

Data curation and automated publication of the landscape adhere to strict data constraints and pipeline controls[^evt-ws-taxonomy-landscape-pr-28]:

- **Data Schema and Categorization**: Entries require standard attributes including `name`, `homepage_url`, `description`, and `project` status (`member`, `incubating`, or `graduated`)[^evt-ws-taxonomy-landscape-pr-27]. Projects such as [goose](../resources/goose.md) are categorized under Autonomous Agent Frameworks with repository attribution to Foundation-hosted namespaces (`github.com/aaif-goose/goose`)[^evt-ws-taxonomy-landscape-pr-27].
- **CI Validation Engine**: A dedicated validator (`validate-landscape.mjs`) parses `landscape.yml` using strict failsafe schemas matching client browser parsing rules (`FAILSAFE_SCHEMA`, `maxDepth`)[^evt-ws-taxonomy-landscape-pr-28].
- **Denial-of-Service and Security Bounds**: The validator enforces a 512 KB file cap, limits total items to 500, restricts the object graph to 5,000 objects and 20,000 references, and rejects YAML aliases, cycles, and merge keys[^evt-ws-taxonomy-landscape-pr-28].
- **Artifact Sanitization**: Build pipelines execute symlink verification (`check-no-symlinks.sh`) across staging and `dist` artifacts to prevent credential and host filesystem leaks when packaging web assets via dereferencing archive tools[^evt-ws-taxonomy-landscape-pr-28].

# Lifecycle History

PR #27 added [goose](../resources/goose.md) to the Autonomous Agent Frameworks category, noting foundation donation metadata[^evt-ws-taxonomy-landscape-pr-27]. PR #28 introduced CI failsafe validation rules, resource budgets, and symlink security checks[^evt-ws-taxonomy-landscape-pr-28].

[^evt-ws-taxonomy-landscape-pr-27]: https://github.com/aaif/ws-taxonomy-landscape/pull/27
[^evt-ws-taxonomy-landscape-pr-28]: https://github.com/aaif/ws-taxonomy-landscape/pull/28
