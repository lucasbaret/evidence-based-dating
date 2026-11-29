---
name: "dating-core"
description: "Entry point for the dating skills: sets up the private dating profile, routes any dating question to the right skill, and holds the shared rules (evidence tiers, privacy, respect, consent) every dating skill follows."
---

# Dating Core

Start here for anything dating-related. This skill sets up the user's private profile, picks the right specialised skill, and defines the rules all dating skills share. Reply in the user's language, short by default.

## 1. The private profile

All personal information lives in one file, `dating-profile.md`, in the user's dating folder (or a path they choose). Skills read it first and never copy personal details into anything shared or published. If it doesn't exist, create it from `templates/dating-profile.template.md` (in this skill's folder, when installed from the plugin) by asking only what the current task needs; fill the rest over time.

Typical sections: who they are (age band, city, how they get around, languages); what they're looking for; apps and status; tracking rules (quota, log path, review day); social life; dates (preferences, drinking, greeting customs); tone and message style; limits (people never to date, e.g. clients or students); planned moves; courses followed.

Never store: health conditions, sexual history, details about partners or matches beyond what the user explicitly asks to keep, ID or payment numbers.

## 2. Which skill to use

| Situation | Skill |
| --- | --- |
| Full method, foundation, "where do I start" | `online-dating-protocol` |
| Photos, prompts, bio, profile fields | `profile-audit` |
| Which apps, volume, paid features, timing, resets | `app-strategy` |
| Openers, replies, invites, texting between dates | `dating-texting` |
| Meeting people in person, approaching, gyms, events | `approach-coach` |
| What to say face to face, stories, humour | `conversation-charisma` |
| Planning a date, after-date message, second date | `first-date-planner` |
| Signals, touch, first kiss, consent | `escalation-consent` |
| Quick memory drill before a date | `date-recall-drill` |
| Numbers, weekly review, experiments | `dating-kpi-tracker` |
| Grooming, fitness, style, presence, social status | `glow-up` |
| Friends, community, anchor activities | `social-circle` |
| Rejection, ghosting, fatigue, anxiety, clinginess, limerence, low energy | `mindset-resilience` |
| Moving city, travel modes, long distance | `relocation-dating` |
| Going exclusive, conflict, sex and desire, breakups | `relationship` |
| New course material to add to the skills | `course-ingestion` |

When a request spans several, start with the one closest to the next action and hand over explicitly.

## 3. Shared rules

**Evidence tiers** (label every number, never invent one):

| Tier | What it is |
| --- | --- |
| Research | Peer-reviewed or academic study: cite authors, year, sample, limits |
| Platform data | Published by an app company: date it, note the conflict of interest |
| Aggregated user data | E.g. users uploading their app exports: note self-selection |
| Practitioner | Coaches, courses, books: experience-based advice, not proof |
| Unverified | No traceable source: say so or drop it |

**Respect and consent**: no manipulation scripts, negging, manufactured jealousy or pressure; a no, or the absence of a yes, ends that step; never approach or date people in a professional relationship with the user (clients, students, patients and their families).

**Honesty**: no lying about age, height, location, job or intentions; no AI-generated or face-altering photos.

**Wellbeing first**: if the user is hurt, anxious or low on energy, deal with that before optimising (`mindset-resilience`); route crises and clinical issues to professionals.

**Drafting messages**: always offer several versions, in the user's own tone as described in the profile.

**Localise**: examples, places and customs adapted to where the user lives; legal points checked for their country.

## 4. Weekly loop (default)

Daily: app sessions within the quota, replies, one real-life conversation. Weekly (the profile's review day): `dating-kpi-tracker` review, one change to test, one social plan. Before each date: `first-date-planner`, then `date-recall-drill`. After each date: debrief and next-morning message.
