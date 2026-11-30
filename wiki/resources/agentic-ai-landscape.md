---
type: resource
title: Agentic AI Ecosystem Landscape
description: Interactive ecosystem map, categorical taxonomy, and validated registry
  structuring open-source agent runtimes, protocols, and developer tooling.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/27
tags:
- landscape
- ecosystem
- taxonomy
- tooling
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:22:03.770715+00:00'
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
The Agentic AI Ecosystem Landscape is an interactive map and categorical catalog curating open-source agent runtimes, multi-agent frameworks, protocols, and infrastructure projects across the agentic AI domain. Maintained by the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md), the landscape indexes both external ecosystem technologies and AAIF-hosted foundational projects.[^evt-ws-taxonomy-landscape-pr-27]

# Architecture / Specification

## Catalog Taxonomy and Project Hosting
Entries in the landscape are categorized into domain clusters, including:
- **Autonomous Agent Frameworks**: Houses agent runtimes and developer environments such as [Goose](../resources/goose.md) (donated to AAIF and hosted under `github.com/aaif-goose/goose`).[^evt-ws-taxonomy-landscape-pr-27]
- **Protocols and Standards**: Open specifications and protocols, including the Model Context Protocol (MCP). Hosted projects carry member status metadata reflecting their foundation affiliation.[^evt-ws-taxonomy-landscape-pr-27]
- **Control Planes and Gateways**: Intermediary routing and policy enforcement tools like [agentgateway](../resources/agentgateway.md).[^evt-ws-taxonomy-landscape-pr-27]

## Automated CI Schema and Data Validation
The landscape data file (`landscape/landscape.yml`) is continuously validated through automated continuous integration (`scripts/validate-landscape.mjs`) to maintain structural and security guarantees:[^evt-ws-taxonomy-landscape-pr-28]
- **Parser Parity**: Evaluated with `js-yaml` using `FAILSAFE_SCHEMA` and matching browser runtime options to ensure string scalars and numeric keys are not misparsed.[^evt-ws-taxonomy-landscape-pr-28]
- **Resource and Complexity Bounds**: Enforces a strict 512 KB file cap, maximum 500 items, and budgets of 5,000 container nodes and 20,000 references to block hostile YAML expansion attacks.[^evt-ws-taxonomy-landscape-pr-28]
- **Integrity Constraints**: Enforces HTTPS URLs, bans credentials and whitespace in endpoints, rejects duplicate names across Unicode normalization forms, and prohibits symlinks via deployment guards.[^evt-ws-taxonomy-landscape-pr-28]

# Lifecycle History
Curated by the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md). Pull requests expanded hosted framework coverage to include Goose[^evt-ws-taxonomy-landscape-pr-27] and instituted automated CI parser validation and complexity bounds.[^evt-ws-taxonomy-landscape-pr-28]

[^evt-ws-taxonomy-landscape-pr-27]: https://github.com/aaif/ws-taxonomy-landscape/pull/27
[^evt-ws-taxonomy-landscape-pr-28]: https://github.com/aaif/ws-taxonomy-landscape/pull/28
