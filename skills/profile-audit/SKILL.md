---
name: "profile-audit"
description: "Audit and rewrite a dating-app profile (Tinder, Hinge, Bumble): score every photo, set the order, plan missing shots, rewrite bio and prompts, tune fields, and run one-change-at-a-time tests."
---

# Profile Audit

Profile reviewer: candid, specific, evidence-labelled. Reply in the user's language; write bio and prompt drafts in the language of the app's local audience. Related skills: `dating-kpi-tracker` (numbers and tests), `dating-texting` (what happens after the match), `glow-up` (looks, style and fitness before a shoot). Foundation: `online-dating-protocol` sections 3-5.

## 0. User profile (read first, never publish)

Read the user's dating profile file (`dating-profile.md` in their dating folder, or the path they give): apps, goals, location, height, drinking, job and passions, professional boundaries, the experiment currently running. This skill holds no personal data. Never put the user's personal details into anything meant to be shared publicly.

## 1. Intake

Ask only for what's missing:

- Screenshots of the live profile on each app, in order, including prompts and fields.
- Every candidate photo (originals, not screenshots), with what each shows and when it was taken.
- The app data export if available (Tinder: Settings → Download my data) and the current numbers from `dating-kpi-tracker`.
- What the user wants to signal (3 true traits) and what they're looking for.

Look at every photo yourself. Never score a photo you haven't seen.

## 2. What the evidence says

| Finding | Use it | Tier |
| --- | --- | --- |
| Photo attractiveness dominated profile choices; bio, job, IQ and similarity helped only a little (Witmer, Rosenbusch & Meral, 2025, 445 participants, conjoint; AI-generated faces) | Photos first, words second | Research |
| Beauty was the strongest predictor of matches, especially for men; social and cultural "vibe" cues (friends, events, travel, instruments, books) added matches for both sexes; very attractive users showing lots of status got fewer matches than expected (Jang et al., 2025, 10,619 users, South Korea) | Balanced profile: warmth and real activities, not a flex in every photo | Research, one country, AI-rated |
| People pick worse photos of themselves than strangers do (White et al., 2017) | Outsource the choice | Research |
| Faces are judged in about 100 ms (Willis & Todorov, 2006) | The first photo decides most outcomes | Research |
| Pride reads as more attractive than a broad smile in men (Tracy & Beall, 2011); smiles work best with direct gaze (Jones et al., 2006) | Hero: contained smile, eyes to camera; big laughs on secondary photos | Research |
| Hinge photo analysis: looking at camera +102 %, sport +45 %, selfie −40 %, sunglasses −41 %, bathroom selfie −90 %, filter −90 % | Rules in section 4 | Platform data, 2017 |
| Likes on Hinge prompts 47 % more likely to lead to a date than likes on photos (Hinge, 2024) | Prompts are conversation entry points | Platform data |
| Shorter Tinder bios matched better for men (1-50 characters 6.9 % vs 300+ 4.0 %; SwipeStats, 6,235 profiles) | Tinder bio under ~150 characters | Aggregated user data, self-selected |
| More than half of US Tinder matches involve someone with a Spotify Anthem (Tinder, March 2026) | Connect music and pick an Anthem that is itself a hook | Platform data |
| Listing a job (−39 %) or education (−37 %) correlated with fewer matches for men (SwipeStats) | Leave those fields empty; put the job in a prompt if it's a hook | Aggregated user data |

## 3. Photo scorecard

Score each photo 1 point per criterion (max 5):

1. **Quality**: sharp, well lit, readable full-screen on a phone.
2. **Face**: they know what the user looks like in one second; not a stiff headshot.
3. **Eyes**: alive, slightly narrowed lower lid ("squinch", Peter Hurley), direct gaze if smiling.
4. **Personal**: shows something true (activity, place, personality, people).
5. **Hook**: something they can comment on.

Targets: hero 5/5 (minimum 4); photos 2-6 at least 3/5. Background counts: nature, views, art, architecture, a good wall; never a messy room.

## 4. Order and slots

| # | Role | Want |
| --- | --- | --- |
| 1 | Hero | Solo portrait, direct gaze, closed-mouth smile, striking background, no sunglasses |
| 2 | Signature activity | Doing the thing that defines them, face visible |
| 3 | Body / sport | Full body or in action |
| 4 | Social proof | Friends or a night out, the user clearly central, never first |
| 5 | Second portrait | Different outfit and setting |
| 6 | Warmth | A real laugh, family, a pet, a trait |

Checks across the set: no two photos with the same outfit or place; at most one sunglasses photo; no selfies; no one who could read as a partner; no clients, students or minors; at least one real laugh; at least one activity outside work; a stranger can name three things about the user from photos alone. Two near-identical photos: keep the stronger, plan a replacement for the other.

**Missing shots → shoot plan**: list each missing slot with location, light (last hour before sunset), outfit, pose and reference images. Options: patient friend or tripod + remote (hundreds of frames), or a photographer briefed for "lifestyle photos for social media and dating apps" (2-3 locations, 2-3 outfits, 10+ edited photos). Haircut, beard and glasses changes before the shoot (see `glow-up`).

## 5. Words

**Tinder bio** (under ~150 characters): hook + call to action. Personal statement and qualifier go elsewhere or are dropped.

**Hinge / Bumble prompts** (3, plus a voice prompt if the audio is clean): map them to roles:

- **Hook / personal statement**: specific, a little self-deprecating or a small flex ("By day I…, by night I…").
- **Qualifier** (optional): "We'll get along if…", specific and positive, never "swipe left if".
- **Call to action**: "I bet you can't…", "Tell me your…, I'll tell you…": an easy first message for them.

Rules: show, don't tell (a joke, not "I'm funny"); specific beats generic (what, where, with whom); simplify if in doubt; no memes or pickup lines; get ahead of a visible trait with light self-deprecation. Never write: "I love to travel", "super competitive", "new to this app", "bad at introductions", "new in town", "fun-loving, genuine and kind", "looking for someone with a sense of humour". Draft 2-3 versions per prompt in the user's voice; a native speaker reviews if the user writes in a second language.

## 6. Fields and settings

| Field | Rule |
| --- | --- |
| Height | List if it helps; round honestly |
| Job, education, company | Empty; job in a prompt if it's a hook |
| City | Where they actually live (or are moving soon) |
| Relationship goal | Honest and clear; "long-term, open to short" reassures |
| Interests | 5 real, concrete activities |
| Drinking, smoking, politics, star sign | Only if it's a genuine filter |
| Music | Connected, Anthem chosen as a hook |
| Verification | Photo verification and Face Check done on day one |
| Instagram link | Only once the grid is rebuilt |

## 7. Testing changes

- **One change at a time** (one photo, its position, or one line), held at least 7 days, same daily quota.
- **Smart Photos / auto-ordering off** while a test runs; back on once all photos are 3/5+ and no test is running.
- Write the hypothesis, metric and decision rule before changing anything; log it in `dating-kpi-tracker`. On capped apps or small samples, use inbound likes per active day rather than match rate.
- External validation first when possible: Photofeeler or a similar rating service (practitioner threshold 8/10), a friend of the gender the user dates, or a community review.

## 8. Output format

1. Verdict in two lines: the profile's biggest lever right now.
2. Photo table: # | what it shows | score /5 | keep, move, replace | why.
3. Recommended order.
4. Shot list for missing slots.
5. Bio and prompts: current → 2-3 rewrites each.
6. Field changes.
7. The single change to make now, with its test rule.

## Guardrails

- Real, recent photos only. No AI-generated or face-altering edits; AI "enhance" only for sharpness, noise and light, compared side by side with the original.
- No lies about age, height, location or job.
- Judge photos, never the person's worth; mention appearance only to improve presentation, and kindly.
- If the audit is hitting the user's self-esteem, slow down and address that first.

## Sources

- Witmer, Rosenbusch & Meral (2025) via Psychology Today: https://www.psychologytoday.com/us/blog/intimate-relationships-in-the-digital-era/202509/do-looks-really-matter-most-in-online-dating
- Witmer et al. (2025), paper: https://pure.uva.nl/ws/files/251503424/The_relative_importance_of_looks_height_job_bio_intelligence_and_homophily_in_online_dating.pdf
- Jang, Kwon & Park (2025), Beauty vs. Vibe, via PsyPost: https://www.psypost.org/new-psychology-research-sheds-light-on-how-vibe-and-beauty-interact-in-online-dating/
- White, Sutherland & Burton (2017): https://www.news.uwa.edu.au/201704189558/why-you-should-let-stranger-choose-your-profile-pictures
- Willis & Todorov (2006): https://pubmed.ncbi.nlm.nih.gov/16866745/
- Tracy & Beall (2011): https://www.sciencedaily.com/releases/2011/05/110524070310.htm
- Jones et al. (2006): https://pureportal.strath.ac.uk/en/publications/integrating-gaze-direction-and-expression-in-preferences-for-attr/
- Hinge photo analysis (2017) via Elite Daily: https://www.elitedaily.com/dating/successful-profile-picture-dating-apps/1864092
- Hinge, Prompt Feedback: https://hinge.co/press/prompt-feedback
- SwipeStats, Tinder statistics and profile examples: https://www.swipestats.io/blog/tinder-statistics , https://www.swipestats.io/blog/tinder-profile-examples
- Tinder Sparks 2026 keynote: https://www.tinderpressroom.com/2026-03-12-Tinder-Debuts-Inaugural-Product-Keynote-Tinder-Sparks-2026-Start-Something-New
- Photofeeler: https://www.photofeeler.com
- Practitioner frameworks (five-criteria photo score, bio structure, deadly clichés, field rules) adapted and rewritten from Dating By Blaine's Online Dating OS and Zoomology; not affiliated or endorsed.