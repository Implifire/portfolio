# Google profile outreach automation

**Type:** Workflow automation with AI agents | **Role:** Designed the process, rules and routines | **Status:** In operation

## Problem
Cold email to local businesses usually fails because it is generic, and it can hurt a domain's reputation if it is careless. I wanted a campaign that is specific to each business, checked before it sends, and capped so it can never run away.

## What I built
A multi-step pipeline for an offer that fixes a business's Google profile first and charges only if the owner is happy.
1. **Research:** pull candidates and a verifiable first line about each business from its live Google listing and website
2. **Live re-check on send day:** if the first line no longer verifies, the run writes a replacement for review instead of sending
3. **Compliance review** by a separate reviewer agent before anything goes out
4. **Gates before every send:** suppression list, sent log, reply check, first-name-only-if-published rule, daily cap across the sending address
5. **Scheduled sends** with exact timing, plain text, no tracking pixels, an opt-out line in every email
6. **One follow-up per contact, ever,** as a reply in the same thread, and only after enough business days
7. **A completion report** to the operator with replies surfaced immediately

## Stack
Scheduled agent routines, Gmail and Google Maps data via connectors, CSV logs for sent and suppressed contacts, markdown review files.

## Lessons
The valuable part is the gates, not the writing. Every rule exists because a shortcut would have embarrassed me or burned the sending domain.

## Outcome
A repeatable, auditable outreach routine. Results and recipient details are not published here.
