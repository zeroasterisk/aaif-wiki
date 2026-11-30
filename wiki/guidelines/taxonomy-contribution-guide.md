---
type: guideline
title: Taxonomy Contribution Guide
description: Technical contribution workflow, automated validation pipelines, and
  review-gated CI testing governing taxonomy updates.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/.github/workflows/validate-taxonomy.yml
tags:
- guideline
- taxonomy
- ci
- testing
- validation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:36:46.305224+00:00'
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

The Taxonomy Contribution Guide defines the technical submission standards, linting procedures, and automated Continuous Integration (CI) verification pipelines governing modifications to AAIF taxonomy data [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]. To safeguard repository integrity and prevent invalid data from merging to main, all contributions undergo automated validation executing schema conformance checks [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5].

# Architecture / Specification

## Continuous Integration Workflow

Taxonomy schema checking is automated via the GitHub Actions workflow `.github/workflows/validate-taxonomy.yml` [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]:
- **Trigger Controls and Compute Guards**: Gated behind maintainer actions rather than anonymous pull request pushes to prevent CI minute exhaustion [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]. The workflow runs on `pull_request_review` events (`submitted`, `edited`) or manual `workflow_dispatch` [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5].
- **Concurrency and Timeouts**: In-progress runs for updated PRs are automatically cancelled via concurrency groups, and jobs are hard-bounded by a 5-minute timeout [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5].
- **Merge-Ref Validation**: Rather than inspecting the PR branch head in isolation—which can predate the test validator harness and dependencies—the runner checks out `refs/pull/<pr>/merge` [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5, ^evt-ws-taxonomy-landscape-pr-107]. This ensures validation evaluates the exact integrated state that would land on main [^evt-ws-taxonomy-landscape-pr-107].
- **Dependency Isolation**: Validation executes under Node.js 20, installing locked dependencies using `npm ci --ignore-scripts` before running `npm run check` [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5].

## Local Validation and Review Readiness

Contributors preparing submissions for the [taxonomy and landscape working group](../working-groups/taxonomy-and-landscape.md) can test their changes locally before submitting a pull request using the same schema suite [^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]. Merge conflicts prevent GitHub from generating the PR merge ref, requiring contributors to rebase before CI validation can pass [^evt-ws-taxonomy-landscape-pr-107].

[^evt-ws-taxonomy-landscape-file-eda84dd4e776-75f907b5]: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/.github/workflows/validate-taxonomy.yml
[^evt-ws-taxonomy-landscape-pr-107]: https://github.com/aaif/ws-taxonomy-landscape/pull/107
