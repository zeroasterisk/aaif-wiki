---
type: skill
title: AAIF Announcement Post Skill
description: Procedural agent skill drafting LinkedIn launch announcements for AAIF
  events under strict privacy guardrails and standardized policy disclosures.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-announcement-post/SKILL.md
tags:
- skill
- social-media
- community-operations
- privacy
- communications
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:42:00.541486+00:00'
sources:
- id: evt-community-events-file-133151709c55-005d77f9
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-announcement-post/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
---

# Overview
The `aaif-announcement-post` skill generates concise, signal-focused LinkedIn announcements when RSVPs open for AAIF chapter or virtual events[^evt-community-events-file-133151709c55-005d77f9]. It automatically ingests structured event details from remote Google Drive trackers or direct user inputs while enforcing strict privacy rules that prevent unvetted attendee or organizer personal data from leaking into public copy or agent reasoning traces[^evt-community-events-file-133151709c55-005d77f9].

# Architecture / Specification
The skill enforces structured formatting, editorial voice, and data sanitization guidelines[^evt-community-events-file-133151709c55-005d77f9]:

- **Structural Standards**: Output copy targets approximately 120 words organized into a one-line hook, logistical details (what, when, where), speaker topics with concrete takeaways, and an RSVP call-to-action linking Luma or Gradual.AI event pages[^evt-community-events-file-133151709c55-005d77f9]. Copy is constrained to at most one emoji and three hashtags[^evt-community-events-file-133151709c55-005d77f9].
- **Privacy and Public-Copy Guardrails**: Enforces that private fields—such as email addresses, phone numbers, door access codes, or unpublished attendee names from intake sheets—are never written to output drafts or conversational replies[^evt-community-events-file-133151709c55-005d77f9]. Agents must refer to omitted fields generically rather than echoing withheld values into session transcripts[^evt-community-events-file-133151709c55-005d77f9].
- **Automated Tracker Ingestion**: Pulls event metadata from centralized chapter trackers via `fetch_tracker.py`, which filters out private contact fields at extraction time to prevent sensitive data from reaching model context[^evt-community-events-file-133151709c55-005d77f9].
- **Mandatory Policy Footers**: Requires every published post to append standing links to the Linux Foundation Code of Conduct and Privacy Policy[^evt-community-events-file-133151709c55-005d77f9].

# Lifecycle History
Maintained as a standard content-generation skill within the `aaif/community-events` repository supporting community chapter organizers[^evt-community-events-file-133151709c55-005d77f9].

# References
- [Community Event Operations](community-event-operations.md)
- [AAIF Check Setup Skill](aaif-check-setup.md)

[^evt-community-events-file-133151709c55-005d77f9]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-announcement-post/SKILL.md
