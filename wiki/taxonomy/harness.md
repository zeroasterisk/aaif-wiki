---
type: taxonomy
title: Harness
description: The runtime execution environment hosting an agent, managing context,
  dispatching tools, and enforcing boundary constraints.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/reporting/2026-08-report.md
tags:
- taxonomy
- universal-terms
- runtime
- harness
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:52:57.210477+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-922f59c26329-fc7cfef2
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/reporting/2026-08-report.md
  author: Julianna Langston
  last_modified: '2026-09-01T09:03:18-04:00'
---

# Overview
A harness is the software execution environment that hosts an AI agent, managing model context, mediating tool dispatch, persisting operational state, and enforcing administrative and security guardrails.[^evt-ws-taxonomy-landscape-file-922f59c26329-fc7cfef2]

# Architecture / Specification
The harness serves as the primary boundary layer between autonomous model reasoning and external host systems. Within the foundation's architectural taxonomy, the term maintains distinct boundaries against neighboring concepts:[^evt-ws-taxonomy-landscape-file-922f59c26329-fc7cfef2]
- **Harness vs. Meta-Harness:** A harness hosts an individual agent session or execution loop, whereas a meta-harness coordinates multiple independent harnesses across distributed workflows.
- **Harness vs. Tool:** A tool is an external capability invoked by an agent, while the harness provides the invocation runtime, serialization, and permission enforcement for that tool.
- **Harness vs. Skill:** A skill provides contextual instructions and prompt-based capabilities loaded into the harness session context.

# Lifecycle History
Admitted into the foundation universal taxonomy and formally merged into the WS Taxonomy & Landscape portal via PR #37 during the August 2026 review cycle.[^evt-ws-taxonomy-landscape-file-922f59c26329-fc7cfef2]

[^evt-ws-taxonomy-landscape-file-922f59c26329-fc7cfef2]: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/reporting/2026-08-report.md
