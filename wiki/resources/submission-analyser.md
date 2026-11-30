---
type: resource
title: Submission Analyser
description: Headless issue triage runner executing Flue 2.0 agent skills via GitHub
  Actions with canary health verification across model providers.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
tags:
- flue
- github-actions
- triage
- testing
- canary
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:08:12.931810+00:00'
sources:
- id: evt-submission-analyser-file-4b56c7c159ef-381bcc10
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
  author: Manik Surtani
  last_modified: '2026-09-29T10:55:53+10:00'
---

# Overview
Submission Analyser is a headless triage execution runner deployed on GitHub Actions to evaluate incoming project issues using Flue 2.0 agent skills without repository write permissions [^evt-submission-analyser-file-4b56c7c159ef-381bcc10]. It runs diagnostic workflows and scheduled health probes to detect model provider regressions, credential invalidations, and interface changes before live triage tasks are affected [^evt-submission-analyser-file-4b56c7c159ef-381bcc10].

# Architecture / Specification
The runner includes an automated daily model canary workflow (`canary.yml`) that exercises the agent against fixed, closed reference issues in dry-run mode (`DRY_RUN=1`) without writing comments or publishing external records [^evt-submission-analyser-file-4b56c7c159ef-381bcc10].

Key design properties include:
- **Dual-Model Matrix Execution**: Evaluates separate matrix legs for primary (e.g., Claude Opus 4.7) and fallback (e.g., GPT-5.4) models with `fail-fast: false` [^evt-submission-analyser-file-4b56c7c159ef-381bcc10]. This prevents a primary provider outage from masking silent breakages on the secondary fallback path.
- **Least-Privilege Inference Scopes**: Operates under strict read-only permissions (`contents: read`, `issues: read`) combined with `copilot-requests: write` to obtain short-lived inference tokens billed to the organization [^evt-submission-analyser-file-4b56c7c159ef-381bcc10]. Publishing secrets (such as Google Drive or Discord credentials) are intentionally withheld from canary execution steps [^evt-submission-analyser-file-4b56c7c159ef-381bcc10].
- **Off-Peak Scheduling**: Scheduled off the top of the hour to avoid GitHub Actions runner queue congestion and scheduling delays [^evt-submission-analyser-file-4b56c7c159ef-381bcc10].

[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
