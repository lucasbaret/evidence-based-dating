---
name: "course-ingestion"
description: "Turn dating course material (PDFs, transcripts, videos, podcasts, screenshots) into verified skill updates: extract the claims, check each against research, keep only what holds, route it to the right skill, and log what was rejected."
---

# Course Ingestion

Pipeline for feeding new material from courses, coaches, books, videos or podcasts into the dating skills. The rule: **only what is proven, or clearly labelled practical advice that is safe and respectful, goes in**. Reply in the user's language; skills stay in English.

## 0. Inputs and setup

- Material: files in the user's dating folder (PDF, transcript, notes), a pasted transcript, a link, or screenshots.
- Read the user's dating profile file (`dating-profile.md`) only to know where personal facts belong; course material itself never goes into the profile unless the user asks.
- Know where verified material waits for a skill that doesn't exist yet: a "pending material" note in the user's project or dating folder.

## 1. Read everything, fix the text

1. Extract the full text (PDF text layer, transcript, OCR on images when needed). Note images you can't see and say so.
2. Fix obvious transcription errors silently (names, numbers, technical terms) when the meaning is clear; flag the ones that change a claim.
3. Skip material already ingested (check dates and the skills' source lists).

## 2. Extract claims

List every distinct claim in a table: claim, type (study, statistic, platform data, anecdote, opinion, technique), source the author gives (if any), and the skill it would feed.

## 3. Verify each claim

For each one, search for the primary source (paper, official report, platform post). Then classify:

| Verdict | Criteria | What happens |
| --- | --- | --- |
| Confirmed | Primary source found and it says what the course says | In, with authors, year, sample and limits |
| Corrected | Source found but the course overstates or misreports it | In, with the accurate version and a note |
| Practitioner | No study, but a safe, respectful, testable technique | In only if useful, labelled "practitioner" |
| Rejected | No source, a social-media poll, a self-selected non-academic survey, a retracted or discredited lab, an anecdote presented as proof, or a technique that is manipulative | Out; added to the rejected list with one line why |

Rules: never invent a number; prefer the paper or an official summary over press coverage; report sample size and design; say "correlational" when it is. If a page is blocked (captcha, paywall), use another copy or say it's unverified; never bypass protections.

## 4. Route to skills

Map each kept item to the skill that owns the topic (see `dating-core` for the map). If no skill exists yet, add it to the pending-material note. If one item fits several skills, put it in one place and cross-reference.

## 5. Write the update

- Propose each skill change as an edit to the current SKILL.md: read the current file first, change only what's needed, update the evidence table and the sources.
- Keep skills generic: no personal details, names, places or numbers from the user's life.
- Reply to the user with: what was added (one line per skill), what was corrected, what was rejected and why (short), and anything unreadable.

## 6. Copyright and attribution

- Facts and ideas can be reused; a course's wording, structure and images can't be copied. Always **rewrite in your own words**, never paste paragraphs, scripts or slides.
- Quotes: at most one short quote (under 15 words) when the exact wording matters, with attribution.
- Credit frameworks in the sources: "adapted and rewritten from {course/author}; not affiliated or endorsed".
- Never include paid course files, screenshots or transcripts in a published repository.

## 7. Output formats

- **Ingestion report**: claims table with verdicts, routed updates, rejected list.
- **Skill update cards**: one edit per affected skill.
- **Pending-material note** update for skills not yet created.

## Guardrails

- Manipulative techniques (negging, manufactured jealousy, pressure, bypassing a no) are documented as rejected, never added as advice.
- Material about the user's own life goes to their profile only when they ask.
- When evidence is mixed, say so; don't pick the convenient side.
