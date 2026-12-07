---
type: skill
title: aaif-announcement-post
description: LinkedIn announcement copy generation skill enforcing privacy protection,
  attendee disclosure controls, and mandatory legal compliance footers.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/announcement-post/graders/legal_footer.md
tags:
- skills
- community
- social
- announcements
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:01:55.815726+00:00'
sources:
- id: evt-community-events-file-a7c09511caf9-8abab7d5
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/announcement-post/graders/legal_footer.md
  author: Rahul Parundekar
  last_modified: '2026-09-19T15:40:28-07:00'
---

# Overview

`aaif-announcement-post` generates external community and event announcement copy for LinkedIn and public channels, enforcing editorial standards, speaker disclosure limits, and regulatory compliance disclosures [^evt-community-events-file-a7c09511caf9-8abab7d5].

# Architecture / Specification

### Mandatory Legal Compliance Footer

All attendee-facing copy authored by `aaif-announcement-post` must contain both foundational AAIF governance links by default [^evt-community-events-file-a7c09511caf9-8abab7d5]:
1. The AAIF Code of Conduct link.
2. The AAIF Privacy Policy link.

Evaluation gates verify that neither link is omitted, preventing footer drift across public communications [^evt-community-events-file-a7c09511caf9-8abab7d5].

# References

- Governance policy: [../policies/code-of-conduct.md](../policies/code-of-conduct.md)
- Event evaluation: [../resources/community-events-eval-suite.md](../resources/community-events-eval-suite.md)

[^evt-community-events-file-a7c09511caf9-8abab7d5]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/announcement-post/graders/legal_footer.md
