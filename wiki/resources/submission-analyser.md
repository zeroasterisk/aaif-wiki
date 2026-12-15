---
type: resource
title: Submission Analyser
description: Headless CI triage agent running under Flue on GitHub Actions with canary
  workflows verifying Copilot provider health and multi-model fallback resiliency.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
tags:
- resource
- ci-cd
- github-actions
- triage
- canary
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:27:23.889343+00:00'
sources:
- id: evt-submission-analyser-file-4b56c7c159ef-381bcc10
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
  author: Manik Surtani
  last_modified: '2026-09-29T10:55:53+10:00'
---

# Overview

The Submission Analyser is an automated, headless GitHub Actions triage agent designed to ingest, classify, and evaluate community issue submissions with zero persistent repository write requirements during diagnostic execution.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10] Built to operate under strict least-privilege boundaries, the tool utilizes ephemeral inference tokens to perform static inspection and automated issue analysis.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

# Architecture / Specification

The system integrates automated model canary testing and fail-safe execution mechanics to safeguard against upstream API shifts and credential expiry:[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

- **Model Canary Workflow**: A dedicated GitHub Actions canary pipeline evaluates upstream model access daily against a static reference issue.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10] The canary verifies endpoints against the GitHub Copilot API using organisation-scoped inference tokens (`copilot-requests: write`) without repository write permissions (`contents: read`, `issues: read`).[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]
- **Dual-Matrix Fallback Resilience**: The canary implements an independent two-leg execution matrix (`fail-fast: false`) verifying both a primary model (`github-copilot/claude-opus-4.7`) and a secondary fallback model (`github-copilot/gpt-5.4`).[^evt-submission-analyser-file-4b56c7c159ef-381bcc10] Decoupled matrix execution ensures that silent regressions or entitlement failures in the fallback tier are surfaced before the primary model experiences an outage.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]
- **Dry-Run Containment**: Canary and diagnostic executions enforce `DRY_RUN=1`, isolating model inference verification from external publish tooling such as Google Docs or Discord dispatchers, thereby minimizing credential exposure.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

# Lifecycle History

The triage agent operates alongside operational diagnostic workflows like [skills/issue-analysis](../skills/issue-analysis.md) to provide continuous verification of foundation intake automation.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
