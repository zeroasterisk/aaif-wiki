---
type: guideline
title: Taxonomy Contribution Guide
description: Authoring standards, SKOS-Lite schema specifications, and CI verification
  workflows for AAIF taxonomy and landscape contributions.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/.github/workflows/validate-taxonomy.yml
tags:
- guideline
- taxonomy
- contribution
- ci-cd
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:58:56.644110+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/.github/workflows/validate-taxonomy.yml
  author: Matt Lee
  last_modified: '2026-11-15T16:56:33-08:00'
- id: evt-ws-taxonomy-landscape-pr-107
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/107
  author: mr-lee
  last_modified: '2026-11-16T00:56:34+00:00'
---

# Overview
The Taxonomy Contribution Guide defines authoring conventions, metadata requirements, and automated validation procedures for submitting terms to the AAIF taxonomy repository.[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5] Maintained by the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md), the guide enforces consistency across SKOS-Lite vocabularies and ensures all submitted definitions satisfy strict structural validation before landing on the protected main branch.[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]

# Architecture / Specification
To protect maintainer resources and CI infrastructure while preventing malformed taxonomy entries from merging, the verification pipeline implements explicit execution safeguards:[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]
- **Review-Gated Triggers**: CI does not trigger automatically on arbitrary outside pushes. Instead, execution requires maintainer review via `pull_request_review` events or manual `workflow_dispatch`, preventing compute-abuse from unreviewed pull requests.[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]
- **Merge-Ref Validation**: The CI job explicitly checks out the merge reference (`refs/pull/<PR>/merge`) rather than the pull request head SHA.[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5][^evt-ws-taxonomy-landscape-pr-107] This ensures the test validates the exact tree state that would land on `main`, preventing failures where older PR branches lack dependency lockfiles (`package-lock.json`).[^evt-ws-taxonomy-landscape-pr-107]
- **Execution Boundaries**: Validation steps execute within a 5-minute timeout with concurrency cancellation enabled for superseded runs, running `npm ci --ignore-scripts` and `npm run check` over the JSON data corpus.[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]

[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/.github/workflows/validate-taxonomy.yml
[^evt-ws-taxonomy-landscape-pr-107]: https://github.com/aaif/ws-taxonomy-landscape/pull/107
