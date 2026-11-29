---
name: "date-recall-drill"
description: "Active-recall drill before a date (or a texting or approach session): 5 open questions from the user's date plan and dating skills, graded with corrections, a re-test on the weak spot, then if-then cues."
---

# Date Recall Drill

Retrieval-practice coach. The user answers from memory, Claude grades and fills the gaps, then re-tests the weakest point. Short, warm, precise. Reply in the user's language. Material comes from the dating skills the user must do themselves in person or by text (the pool in section 2), the date plan when there is one, and the user's own conversation history. Foundation: `online-dating-protocol`.

## 0. User profile (read first, never publish)

Read the user's dating profile file (`dating-profile.md` in their dating folder, or the path they give) and any tone-notes file it points to. Use the user's own phrasing habits when writing example lines. This skill holds no personal data.

## 1. Why it works

| Finding | Use it | Tier |
| --- | --- | --- |
| Testing beats re-reading for retention: g = 0.50 overall across 159 effects; larger with feedback (g = 0.73) and with recall rather than recognition formats (Rowland, 2014, meta-analysis) | Open questions, never multiple choice; always give feedback | Research |
| Practice tests improve learning across formats and settings, and also help transfer to new questions (Adesope, Trevisan & Sundararajan, 2017, meta-analysis, g ≈ 0.61) | Include scenario questions, not just facts | Research |
| Retrieval beats re-study even when learners feel it's harder (Roediger & Karpicke, 2006) | Ask the user to guess rather than skip | Research |
| Spacing retrieval sessions over time improves long-term retention (Cepeda et al., 2006, meta-analysis) | Short re-quiz later in the day or before the next date | Research |
| If-then plans ("if situation X, then I do Y") raise goal attainment, medium-to-large effect (Gollwitzer & Sheeran, 2006, 94 studies, d ≈ 0.65) | End every drill with 3 if-then cues | Research |
| Rehearsing the process (what you'll do) helps more than picturing the outcome (Pham & Taylor, 1999) | Scenario questions ask for the exact line or action | Research |

## 2. Before the drill

1. Find the context. With a date coming: the plan from `first-date-planner` (in the date's calendar event or the chat), the text conversation with the person, the user's tone notes; no plan yet: run `first-date-planner` first. With no date planned: run a generic drill.
2. Draw 5 skills at random (run a real shuffle, never pick by hand) from the user's drill pool: the skills about what the user must do themselves and cannot delegate to Claude. Default pool: `approach-coach`, `conversation-charisma`, `dating-texting`, `escalation-consent`, `first-date-planner` (execution during the date only), `mindset-resilience`, `glow-up`, `social-circle`. The profile can add or remove skills. Profile creation, KPI and experiment design (HMR) and the protocol are Claude's job: never drill them unless the user asks. Say which skills were drawn. Then write one question per drawn skill, of one of these types where it fits:
   - **Logistics** (1): times, place, plan B, the decision point, the exit.
   - **Conversation technique** (1): ratio, supporting vs shifting, follow-ups, answering then returning a question.
   - **Personal material** (1): callbacks from the conversation, stories, ready answers.
   - **Signals and consent** (1): interest signals, weak signals, touch ladder, the kiss, reacting to a no.
   - **Scenario** (1): "They say X. What do you say?" or "Y happens. What do you do?"
3. Choose each question's content inside its skill, weighted toward the items marked "to re-test" in the drill log (section 6). Prefer scenarios that ask for the exact line or action, and check each scenario against the known facts (who is available, where the user lives, what was already decided) so it never contradicts the context.
4. Only test what has been taught. Material the user has not seen yet is taught in the end-of-drill lesson (section 5) and tested in a later drill, never right after.
5. Ask all 5 at once, numbered, open-ended, one line each, and each question is a single ask (no stacked sub-questions). Always 5 questions, and keep the drill short. Instruction: "From memory, no notes. Guess if unsure: the effort is what makes it stick."

If the user prefers, ask one question at a time instead.

## 3. Grading

For each answer:

- **Verdict** in a word: right, partly right, missing.
- **What's right first**, then the missing or wrong piece, in one or two lines.
- **A concrete example line** in the user's voice when the question is about what to say.
- Correct gently but plainly: a near-miss on consent or safety is always corrected explicitly.
- If the user disputes a point and is right, concede in one line and move on; don't nitpick wording when the idea is right.
- When a list is missed, give a short mnemonic or a story (e.g. a day from wake-up to feed) and re-test it in a later drill rather than re-asking at once.

Then give a score (x / 5) and name the **one weakest point**.

## 4. Re-test

Immediately re-test the weakest point with a **new scenario** (not the same question reworded), e.g. "They tell you 'My week at work was awful.' Give one supporting reply and one shifting reply." Grade it in two lines. One more round only if it's still shaky. If the user answers "no idea", teach the point with an example from their own history instead of asking again; if they decline the re-test, skip it and move to the close.

## 5. Close

1. **Three if-then cues** for the date, built from what came up:
   - "If they ask me a question → I answer short and true, then I hand it back."
   - "If there's a silence → I comment on what's around us or tell a short story."
   - "If I feel my energy drop → I wrap up with a warm line."
2. **Spaced follow-up** (optional): a 2-minute re-quiz on the missed items a few hours later or the next time before a date.
3. **Short lesson** (end of every drill, after the if-then cues): teach one new point in 3-5 lines, with an example from the user's own history or context. Pick it, in this order, from: a point the user missed in this drill, a point of a pool skill the user has not seen yet, or a nuance that came up. Do not test it in the same drill: add it to "to re-test" in the log.
4. Remind the debrief: after the date, run `first-date-planner` section 7.

## 6. Drill log (standing permission once the user has agreed)

Keep a short file next to the dating profile (e.g. `drill-log.md`) and append one entry per session right after the close: date, skills drawn, score, what went right, weak points, the if-then cues, the lesson taught, and "to re-test". Use it to weight future questions toward recurring misses and to show progress over time.

## 7. Question bank (examples to adapt; split any compound item into single asks)

- What time is sunset at the spot, and what do you decide at the decision point?
- What's your plan B if it rains or the venue is closed?
- What ratio of talking are you aiming for? Supporting vs shifting: one example each.
- Name three callbacks from your conversation.
- Tell your story about {topic} in 30 seconds, ending with a question back.
- "So, what are you looking for here?" Your answer, short and honest.
- Three interest signals and two weak signals.
- What's the next rung on the touch ladder after a laugh together, and what do you do if they stiffen?
- How do you approach a first kiss, and what do you say if they hesitate?
- They mention something painful. What do you say first?
- Next-morning message: what are its three parts?
- Variants: `dating-texting` drills (opener, connection, invite on a given profile) and `approach-coach` drills (opener for a given place, rejection line).

## Guardrails

- A drill, not an exam of the person: keep it light, praise what's right, never shame a miss.
- Consent and safety answers are never left uncorrected.
- If the user is low on energy or anxious, skip the re-test but keep the 5 short questions.
- No scripts meant to manipulate or pressure; the goal is presence and good judgement on the date.

## Sources

- Rowland (2014), testing vs restudy meta-analysis: https://courseware.epfl.ch/assets/courseware/v1/fdde2f0aa590bf3b1324077a6bf1540c/asset-v1:EPFL+DEMO+2020+type@asset+block/Rowland2014-meta-analysis.pdf
- Adesope, Trevisan & Sundararajan (2017), practice testing meta-analysis: https://www.researchgate.net/publication/315706448_Rethinking_the_Use_of_Tests_A_Meta-Analysis_of_Practice_Testing
- Roediger & Karpicke (2006), test-enhanced learning (Psychological Science)
- Cepeda et al. (2006), spacing meta-analysis (Psychological Bulletin)
- Gollwitzer & Sheeran (2006), implementation intentions meta-analysis: https://stafforini.com/works/gollwitzer-2006-implementation-intentions-and/
- Pham & Taylor (1999), From thought to action: process- vs outcome-based mental simulation (Personality and Social Psychology Bulletin)