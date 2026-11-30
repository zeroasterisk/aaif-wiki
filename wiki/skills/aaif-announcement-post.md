---
type: skill
title: aaif-announcement-post
description: LinkedIn announcement copy generation skill enforcing privacy protection,
  attendee disclosure controls, and brand voice.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-announcement-post/SKILL.md
tags:
- skills
- social-media
- copywriting
- privacy
- events
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:19:55.382759+00:00'
sources:
- id: evt-community-events-file-133151709c55-005d77f9
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-announcement-post/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-file-06572a96a58d-9d2d11f7
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/CHANGELOG.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
---

# Overview
`aaif-announcement-post` is an editorial agent skill within the AAIF Community Events Toolkit that drafts concise LinkedIn launch posts when event registrations open[^evt-community-events-file-133151709c55-005d77f9]. The skill formats public event notifications to highlight technical takeaways and community practices while enforcing strict boundary constraints around private attendee data and non-promotional tone[^evt-community-events-file-133151709c55-005d77f9].

# Architecture / Specification
The skill enforces structural, stylistic, and privacy invariants on all generated outputs:

### Composition Rules
- **Structure**: Every post consists of a one-line hook, logistical details (what, when, where), speaker and session highlights with a single core takeaway, and an explicit RSVP link (such as Luma or Gradual.AI)[^evt-community-events-file-133151709c55-005d77f9].
- **Length and Layout**: Targets approximately 120 scannable words, permitting at most one emoji and a maximum of three hashtags[^evt-community-events-file-133151709c55-005d77f9].
- **Editorial Tone**: Adheres to a builder-to-builder house voice, prioritizing concrete practice over vendor promotion and avoiding vanity attendee metrics[^evt-community-events-file-133151709c55-005d77f9].
- **Standard Footer**: Mandates an ending line linking to the Linux Foundation Code of Conduct and Privacy Policy[^evt-community-events-file-133151709c55-005d77f9].

### Public-Copy Rule and PII Isolation
Because all skill output is intended for public posting, strict information shielding is applied[^evt-community-events-file-133151709c55-005d77f9]:
- **Data Withholding**: Private operational details—including email addresses, phone numbers, venue door codes, and attendee names from intake rows—must never be output in the draft or echoed back in agent responses[^evt-community-events-file-133151709c55-005d77f9].
- **Field Naming**: When explaining omitted data, agents must reference field names rather than repeating the sensitive values[^evt-community-events-file-133151709c55-005d77f9].
- **Tracker Resolution**: Event metadata can be retrieved automatically from event trackers via `fetch_tracker.py`, which strips private contact details before presenting values to the prompt context[^evt-community-events-file-133151709c55-005d77f9].

Related skills include [community-event-operations](community-event-operations.md) and [aaif-check-setup](aaif-check-setup.md).

[^evt-community-events-file-133151709c55-005d77f9]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-announcement-post/SKILL.md
