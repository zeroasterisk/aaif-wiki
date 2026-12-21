---
type: resource
title: Informational Value Protocol (IVP)
description: Experimental interchange protocol and reference schemas tracking human
  and agent contributions, artifact lineage, and contestable economic assertions across
  agent workflows.
resource: https://github.com/aaif/project-proposals/issues/85
tags:
- protocol
- provenance
- lineage
- mcp
- accounting
- sandbox
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:25:09.013546+00:00'
sources:
- id: evt-project-proposals-issue-85
  resource: https://github.com/aaif/project-proposals/issues/85
  author: InclusionScore
  last_modified: '2026-12-21T16:21:28+00:00'
---

# Overview
The Informational Value Protocol (IVP) is an experimental payload-layer interchange protocol designed to record human and agent contributions, artifact lineage, and economic assertions across agentic workflows.[^evt-project-proposals-issue-85] Submitted as a proposed Sandbox project within the Agentic AI Foundation, IVP establishes an engine-neutral schema that distinguishes between reported context anchors, quantitative estimates, proposed revenue participation, and actual distributed compensation without imposing proprietary valuation algorithms or entitlement rules.[^evt-project-proposals-issue-85]

# Architecture / Specification
IVP version 0.1.0a1 provides closed JSON Schemas, a Python reference implementation, and local SQLite revision storage.[^evt-project-proposals-issue-85] Its operational interface includes a Model Context Protocol (../standards/agent-plugins.md) stdio binding supporting initialization, ping, tool listing, and tool invocation routines.[^evt-project-proposals-issue-85]

Key structural properties include:
- **Separation of Concerns**: Decouples subjective economic assertions from immutable lineage records, allowing competing valuation engines to submit coexisting assertions over the same trace.[^evt-project-proposals-issue-85]
- **Neutral Representation**: Maintains symmetric schema representations for human and autonomous agent inputs across multi-stage execution pipelines.[^evt-project-proposals-issue-85]
- **Minimal Transport Footprint**: Operates strictly as a payload specification over existing transports such as stdio without requiring proprietary gateway dependencies or agent framework lock-in.[^evt-project-proposals-issue-85]

# Lifecycle History
In December 2026, James Felton Keith submitted IVP as an issue proposal for AAIF Sandbox status under an Apache 2.0 license.[^evt-project-proposals-issue-85] The initial implementation includes a deterministic three-process demonstration validating synthetic multi-agent lineage collection and coexisting valuation claims.[^evt-project-proposals-issue-85]

# References
- [Informational Value Protocol Repository](https://github.com/InclusionScore/informational-value-protocol)

[^evt-project-proposals-issue-85]: https://github.com/aaif/project-proposals/issues/85
