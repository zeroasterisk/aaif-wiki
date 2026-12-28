---
type: resource
title: Agentic Use Case Inventory
description: Empirical catalog classifying production agentic workflows across cross-industry,
  engineering, and vertical domains.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/README.md
tags:
- workflows
- inventory
- use-cases
- empirical-evidence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:45:59.156184+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/README.md
  author: Jodee Varney
  last_modified: '2026-10-01T07:36:14-07:00'
- id: evt-wg-workflows-and-process-integration-pr-46
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/46
  author: jodeev
  last_modified: '2026-10-01T14:36:15+00:00'
---

# Overview

The Agentic Use Case Inventory is a curated, empirical catalog created by the Workflows & Process Integration Working Group's Critical Use Cases workstream to record explicit workflow patterns emerging from real deployed agentic applications.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303] Rather than prioritizing abstract or theoretical designs, the inventory catalogs specific, named, real-world implementations to reveal recurring workflow shapes—combinations of classification dimensions spanning varied industries and operating contexts.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]

Related foundational resources include the analytical schema in [Agentic Use Case Classification](../resources/agentic-use-case-classification.md) and broader comparative studies in [Agentic Workflow Patterns Comparison](../resources/agentic-workflow-patterns-comparison.md).

# Architecture / Specification

The inventory workstream maintains three core documents under `workstreams/critical-use-cases/`:[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]

- `README.md`: Workstream purpose, directory layout, citation thresholds, and governance status.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]
- `schema-agentic-use-cases.md`: Column definitions, classification values, and open evaluation questions.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]
- `use-case-inventory.md`: The central tabular inventory recording individual production implementations.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]

### Evidentiary Standard

Every use case row requires publicly accessible, independently verifiable proof of production deployment, applying a tiered hierarchy:[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]

- **Target & Minimums**: At least one verified citation is mandatory per entry; three verified citations serve as the target.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]
- **Preferred Sources**: Vendor product announcements or primary technical releases detailing named customer deployments in active production (e.g., Cohere Health with BSIM, Abridge with Northwell, PagerDuty with Chicago Trading Company).[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]
- **Acceptable Sources**: Vendor product pages demonstrating strong feature evidence of production deployment at scale, even without an explicitly named customer.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]
- **Excluded Sources**: Analyst commentary, secondary blog posts, academic papers, market projections, individual personal accounts, or unverified implementer notes.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303] Supplementary technical whitepapers or guides may be cited in classification rationale fields only when directly explaining an already-cited deployment.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]

# Lifecycle History

The category groupings, structural schema, and evidentiary rules were submitted as stable deliverables for Working Group vote, while individual rows and citation values remain under ongoing verification.[^evt-wg-workflows-and-process-integration-pr-46]

# References

- Workstream documentation in `aaif/wg-workflows-and-process-integration`.[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303] [^evt-wg-workflows-and-process-integration-pr-46]

[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/README.md
[^evt-wg-workflows-and-process-integration-pr-46]: https://github.com/aaif/wg-workflows-and-process-integration/pull/46
