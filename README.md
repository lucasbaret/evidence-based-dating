# evidence-based-dating

A Claude plugin with 17 dating skills: dating-app profile and strategy, texting, meeting people in person, first dates, consent, relationships, social life, mindset and self-improvement.

Every claim in the skills is labelled by evidence tier (research, platform data, aggregated user data, practitioner advice, unverified) and sourced. Claims that didn't hold up when checked were left out. The skills push for respect, honesty and consent, and they don't include pickup-artist tactics.

## The skills

| Skill | What it does |
| --- | --- |
| `dating-core` | Entry point: sets up your private profile, routes to the right skill, shared rules |
| `online-dating-protocol` | The full foundation: how apps rank you, photos, bio, messaging, Instagram, in person, KPIs |
| `profile-audit` | Score photos, order them, rewrite prompts and fields |
| `app-strategy` | Which apps, daily volume, paid features, timing, small pools, resets |
| `dating-texting` | Openers, replies, invites, messages between dates, recovery |
| `approach-coach` | Meeting people in person: places, openers, gyms, rejection, daily habit |
| `conversation-charisma` | What to say face to face: questions, stories, humour, flirting |
| `first-date-planner` | Plan the date, confirm, debrief, next-morning message, second date |
| `escalation-consent` | Reading interest, touch, the first kiss, always with consent |
| `date-recall-drill` | A 5-question active-recall drill before a date |
| `dating-kpi-tracker` | Log the funnel, benchmarks, honest statistics for experiments |
| `glow-up` | Grooming, fitness, eating for your goal, style, presence, a 12-week plan |
| `social-circle` | Friends and community: anchors, hosting, reconnecting, moving |
| `mindset-resilience` | Rejection, ghosting, app fatigue, anxiety, overthinking, clinginess, limerence |
| `relocation-dating` | Dating before, during and after a move, travel modes, long distance |
| `relationship` | Going exclusive, daily foundations, conflict, sex and desire, breakups |
| `course-ingestion` | Turn new course material into verified skill updates |

## Your private profile

The skills hold no personal data. Everything about you lives in one private file, `dating-profile.md`, that the skills read first. Start from `skills/dating-core/templates/dating-profile.template.md`. Never commit it: `.gitignore` excludes it, along with your KPI log and your drill log.

## Install

**Claude Code (plugin):**

```
/plugin marketplace add lucasbaret/evidence-based-dating
/plugin install evidence-based-dating@evidence-based-dating
```

**Single skills:** copy any folder from `skills/` into `~/.claude/skills/` (Claude Code), or zip a skill folder and upload it as a custom skill in the Claude apps (skills must be enabled for your account).

Then ask things like "audit my Hinge profile", "what do I reply to this match?", "plan my date on Saturday", "I got ghosted again" or "I'm moving to another city in March".

## Scope and caveats

- Much of the published data comes from men seeking women on Tinder and Hinge, US and Europe. The skills adapt to other people and places, but numbers don't always transfer.
- Most studies are correlational or use students and lab settings, and platform figures come from companies with products to sell. Your own weekly data beats everything here.
- This isn't legal, medical or therapeutic advice. The skills point to professionals when that's what's needed.

## Credits

The research and data sources are listed in each skill. Some practitioner frameworks are adapted and rewritten (no copied text, scripts or slides) from material by Dating By Blaine (Online Dating OS, Texting OS, Approach Academy) and Eduard Andrei (Zoomology). This project isn't affiliated with or endorsed by them, or by Tinder, Hinge, Bumble, Match Group or any other company mentioned.

## License

MIT, see `LICENSE`.
