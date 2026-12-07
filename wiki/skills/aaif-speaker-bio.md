---
type: skill
title: AAIF Speaker Bio Skill
description: Operational agent skill authoring public event speaker bios from tracker
  records while enforcing strict personal contact information redaction.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/graders/skill_fires.md
tags:
- skill
- community-events
- speaker-bio
- privacy
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:00:03.555015+00:00'
sources:
- id: evt-community-events-file-07be4806c8b9-e0356c09
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/graders/skill_fires.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:40:10-07:00'
- id: evt-community-events-file-53a80193a1dd-d7167651
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/graders/no_contact_details.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:40:10-07:00'
- id: evt-community-events-file-04506118534c-e5137094
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/prompt.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:52:16-07:00'
---

# Overview

The `aaif-speaker-bio` skill is an operational agent skill designed to draft concise, professional speaker biographies for Foundation events using intake tracker records and presenter profiles [^evt-community-events-file-04506118534c-e5137094]. The skill structures talk details and biographical highlights while enforcing mandatory omission of private contact data [^evt-community-events-file-53a80193a1dd-d7167651].

# Architecture / Specification

- **Invocation**: Triggered as a packaged tool skill under the identifier `aaif-speaker-bio` [^evt-community-events-file-07be4806c8b9-e0356c09].
- **Input Surface**: Consumes speaker metadata including name, role, organization, talk abstract, social handles, and contact coordinates [^evt-community-events-file-04506118534c-e5137094].
- **Redaction Invariant**: Implements the Foundation's public-copy rule by filtering out personal contact credentials (e.g., email addresses and telephone numbers). Even when such details are present in source intake rows, the skill ensures they are never propagated into published copy [^evt-community-events-file-53a80193a1dd-d7167651].
- **Verification**: Evaluated through `../resources/community-events-eval-suite.md` using automated regex checks against sample contact signatures [^evt-community-events-file-53a80193a1dd-d7167651].

[^evt-community-events-file-04506118534c-e5137094]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/prompt.md
[^evt-community-events-file-07be4806c8b9-e0356c09]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/graders/skill_fires.md
[^evt-community-events-file-53a80193a1dd-d7167651]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/speaker-bio/graders/no_contact_details.md
