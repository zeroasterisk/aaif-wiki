---
type: resource
title: Agentic AI Landscape
description: Interactive market map, validated catalog, and static web platform categorizing
  open-source agent runtimes, protocols, and developer infrastructure across the ecosystem.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/27
tags:
- landscape
- taxonomy
- tooling
- ecosystem
- catalog
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:58:03.166392+00:00'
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
The Agentic AI Landscape is an open-source catalog and interactive visualization maintained by the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md) to map autonomous agent frameworks, protocols, gateways, and runtime tooling.[^evt-ws-taxonomy-landscape-pr-27] Governed through structured data records in `landscape/landscape.yml`, the project publishes metadata on open-source and foundation-hosted projects—including [Goose](../resources/goose.md) and [AgentGateway](../resources/agentgateway.md)—under unified schema definitions.[^evt-ws-taxonomy-landscape-pr-27][^evt-ws-taxonomy-landscape-pr-28]

# Architecture / Specification
The landscape architecture consists of a declarative YAML dataset, automated pull-request validation pipelines, and a client-side static web application.[^evt-ws-taxonomy-landscape-pr-28]

## Data Schema and CI Validation
Ecosystem entries are declared in `landscape/landscape.yml` conforming to `docs/data-schemas.md`.[^evt-ws-taxonomy-landscape-pr-27] Continuous integration enforces validation via `scripts/validate-landscape.mjs` using `FAILSAFE_SCHEMA` to guarantee parser parity between Node.js test environments and the client browser (`app.js`):[^evt-ws-taxonomy-landscape-pr-28]
- **Structural Constraints**: Validates category and subcategory hierarchies, required fields (`name`, `homepage_url`, `description`, `project`), optional URLs (`repo_url`), HTTPS protocol requirements, and Unicode-normalized uniqueness across project names.[^evt-ws-taxonomy-landscape-pr-27][^evt-ws-taxonomy-landscape-pr-28]
- **Execution and File Budgets**: Limits file size to 512 KB, total catalog items to 500, and restricts the object graph to 5,000 objects or arrays and 20,000 references to halt processing of hostile payloads.[^evt-ws-taxonomy-landscape-pr-28]
- **Alias Controls**: Prohibits YAML merge keys, node cycles, and reused object or array nodes while restricting references to bounded scalar aliases.[^evt-ws-taxonomy-landscape-pr-28]

## Runtime Security and Deployment Gates
The browser frontend uses identical fail-safe parser settings to prevent type confusion and implements bounded regular-expression search traversal with shared match budgets and Unicode case-folding.[^evt-ws-taxonomy-landscape-pr-28] Deployment automation executes `scripts/check-no-symlinks.sh` before and after static site generation to verify that no symbolic links are included in `dist`, mitigating symlink dereferencing disclosures during GitHub Pages packaging.[^evt-ws-taxonomy-landscape-pr-28]

# Lifecycle History
- **Project Categorization**: Introduced classification for launch-donated hosted projects including [Goose](../resources/goose.md) under Autonomous Agent Frameworks.[^evt-ws-taxonomy-landscape-pr-27]
- **CI Validation Hardening**: Deployed automated data schema verification, parser parity checks, and artifact symlink guards on pull requests.[^evt-ws-taxonomy-landscape-pr-28]

# References
- AAIF Taxonomy and Landscape Repository: `https://github.com/aaif/ws-taxonomy-landscape`[^evt-ws-taxonomy-landscape-pr-27][^evt-ws-taxonomy-landscape-pr-28]

[^evt-ws-taxonomy-landscape-pr-27]: https://github.com/aaif/ws-taxonomy-landscape/pull/27
[^evt-ws-taxonomy-landscape-pr-28]: https://github.com/aaif/ws-taxonomy-landscape/pull/28
