---
type: skill
title: AAIF Triage Intake Skill
description: Operational agent skill reviewing pending community intake queues, filtering
  multi-role submissions, and generating applicant digests across organizer, speaker,
  host, and collaborator submissions.
resource: https://github.com/aaif/community-events/pull/59
tags:
- aaif
- skill
- community
- intake
- triage
- operations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:38:53.697841+00:00'
sources:
- id: evt-community-events-pr-59
  resource: https://github.com/aaif/community-events/pull/59
  author: rparundekar
  last_modified: '2026-10-09T18:08:39+00:00'
---

# Overview
The AAIF Triage Intake Skill is an operational procedure and automation agent skill that scans pending community intake submissions, validates multi-role applicant entries, and generates summary digests for operational reviewers [^evt-community-events-pr-59]. It monitors applicant responses across discrete role gates—organizers, speakers, hosts, and collaborators—to ensure applicant data is correctly staged for chapter review and onboarding [^evt-community-events-pr-59].

Related operational skills and resources include [AAIF Clean Data](aaif-clean-data.md), [Community Event Operations](community-event-operations.md), and [Community Events Evaluation Suite](../resources/community-events-eval-suite.md).

# Architecture / Specification
The triage workflow evaluates incoming submissions against normalized per-role question fields rather than a single selection input [^evt-community-events-pr-59]:
- **Role Filtering**: Inspects explicit Yes/No gate columns for each recognized engagement role (organize, speak, offer venue, collaborate), allowing a single applicant to apply across multiple distinct paths [^evt-community-events-pr-59].
- **Collaborator Intake**: Ingests partner and marketing collaboration submissions onto a dedicated Collaborators role tab in Intake Ops, surfacing collaborator applicant counts within the triage digest [^evt-community-events-pr-59].
- **Missing Column Guards**: Flags missing form columns with explicit cell warnings to prevent sheet formula evaluation failures from silently suppressing applicant rows [^evt-community-events-pr-59].
- **Review Digest Generation**: Produces categorized queue summaries reflecting pending applications by chapter and engagement track [^evt-community-events-pr-59].

# Lifecycle History
In October 2026, the intake architecture was upgraded from a single-selection interest prompt to per-role gate questions, adding the Collaborators role tab and updating the triage digest to account for multi-role submissions without regressing legacy records [^evt-community-events-pr-59].

[^evt-community-events-pr-59]: https://github.com/aaif/community-events/pull/59
