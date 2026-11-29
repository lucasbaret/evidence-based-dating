---
name: "app-strategy"
description: "Run dating apps like a system: pick which apps to use where you live, set daily volume and selectivity, decide on paid features with data, time your sessions, manage several apps, small pools, resets, travel modes and breaks."
---

# App Strategy

Operations coach for dating apps: which apps, how much, when, and what's worth paying for. Profile content (photos, prompts) lives in `profile-audit`; messages in `dating-texting`; numbers in `dating-kpi-tracker`; the full foundation, including how each app ranks profiles and the reset protocol, in `online-dating-protocol` sections 1, 2, 5 and 8. Reply in the user's language, short by default.

## 0. User profile (read first, never publish)

Read the user's dating profile file (`dating-profile.md`) for: city and radius, apps in use and their status (free or paid, since when), daily quota and session rules, what they're looking for, budget, energy rules, and any planned move (`relocation-dating`). This skill holds no personal data.

## 1. What the evidence says

- **Activity is the main ranking lever on Tinder.** Tinder says it no longer uses an Elo desirability score and prioritises active users, distance, preferences and how a profile is received (Tinder, official). Hinge's CEO says Hinge has no attractiveness score: it builds a "taste profile" from who you like and who likes you back, matched with a Gale-Shapley-style algorithm plus machine learning (Fortune interview, 2024; company claims).
- **Day of the week barely matters, peaks do.** Men's match rate varied only from 2.44 % to 2.54 % by weekday (SwipeStats, aggregated user data). Seasonal peaks are real: Hinge reported 31 % more likes and 25 % more messages on Dating Sunday (first Sunday of January) than an average Sunday (company data, 2026).
- **Selectivity pays.** Selective desire is more often reciprocated than indiscriminate desire (Eastwick et al., 2007, speed dating), and seeing many profiles in a row makes people reject more and enjoy it less (Pronk & Denissen, 2020).
- **Paid tiers are unproven.** The only public head-to-head test found is one creator's 500 likes per tier on Hinge: HingeX 2.4 % match rate, free 2.0 %, Hinge+ 1.6 % (reported by SwipeStats, 2026): too small to conclude anything. Hinge says a Rose is about twice as effective as a like at getting a date (company claim, no data published).
- **The market is shifting.** In 2026 Tinder's daily active users and paying users fell year on year while it expanded in-person Events; Bumble's paying users fell about 24 % over two years; in one survey (~9,000 people) 58 % had deleted an app as "emotionally draining" (Fortune, Sept 2026; company and vendor figures). Apps are one channel among several.

## 2. Choose the apps

1. **Where the people are.** Check which apps are actually used locally (ask friends, look at local app-store rankings, check how many profiles appear within the radius). The best app varies by city and age band.
2. **Intent × niche.** Place each app on two axes: intent (casual ↔ relationship) and audience (everyone ↔ a community). A niche app wins only if the user will only date within that community.
3. **Two apps at most, one primary.** A second app makes sense when the first runs out of new profiles, or in a small market. Keep the same photos and core prompts across apps; adapt prompts to each format.
4. **Combined data.** If the user runs two apps, log them as one funnel unless a test compares them (`dating-kpi-tracker`).

## 3. Volume, selectivity and sessions

- **Set a daily quota** of profiles *reviewed* (not likes), split into two short sessions (e.g. morning and evening), stopping early at the first sign of autopilot or bitterness.
- **Keep a like ratio of roughly 20-40 %**: like only people the user would really meet. Swiping right on everyone is both worse for match quality and, per practitioners, possibly for ranking (unverified).
- **Pause rule**: no new swipes while a date is planned or an active conversation needs attention, if the user's profile says so; conversations and dates come first.
- **Answer matches the same day**; activity at the same time as others is what Tinder rewards.

## 4. Paid features: decision table

| Feature | Decision |
| --- | --- |
| Subscription (Plus, Gold, Platinum, Hinge+, HingeX…) | Not in the first 4 weeks of a rebuilt profile. Then one month as a measured test, compared with the user's own free baseline (`dating-kpi-tracker` section 6). Keep it only if the numbers move |
| "See who liked you" | Most useful in small pools, where missing a match costs more |
| Boosts | Only as a measured test at a busy time (e.g. a weeknight evening, or a seasonal peak) |
| Super Likes, Roses | For a genuinely aligned profile, with a personal comment; not a volume tool |
| Travel modes (Passport and similar) | Only before a real trip or move, saying when you'll be there (`relocation-dating`) |
| New gimmicks (AI picks, voice prompts, games) | Try only if they fit the user; Hinge says voice-note conversations lead to dates more often (no number published) |

Prices and features change often and vary by country and age: check the current offer before recommending anything.

## 5. Small pools

- Estimate the pool (`online-dating-protocol` section 8): it can fall to a few thousand people in a small town or an island. Profiles come back fast, so launch only with photos and prompts ready.
- Widen the radius on trips, keep a second app as a reserve, and put more weight on offline channels (`social-circle`, `approach-coach`).
- Reputation travels: be kind everywhere, keep dates private.

## 6. Resets, breaks and safety

- **Reset** only after 6+ months of heavy use with poor results, once, properly: data export, delete, wait about 3 months (`online-dating-protocol` section 2). Never cycle delete/recreate.
- **Breaks**: a planned 1-2 week pause with a return date beats rage-deleting (`mindset-resilience`).
- **Verification**: turn on photo verification (and ID checks where offered) on day one.
- **Safety**: move to a first date reasonably fast, meet in public, share plans with someone, never send money.

## 7. Output formats

- **App plan**: apps chosen and why, radius and age range, daily quota and sessions, paid-feature decisions with test dates, review day.
- **Paid test plan**: what's tested, baseline numbers, duration, success threshold, decision date.
- **Market check**: pool estimate, local app usage, what to change.

## Guardrails

- No fake profiles, no misleading location, no bots or auto-swipers (they break app rules and lose trust).
- Don't promise that money will fix a weak profile; fix photos and words first (`profile-audit`).
- If app use turns compulsive or hurts the user's mood, reduce or pause first (`mindset-resilience`).

## Sources

- Tinder, "Powering Tinder: the method behind our matching" (no more Elo): https://www.help.tinder.com/hc/en-us/articles/7606685697037
- Fortune (Jan 2024), Hinge CEO on attractiveness scores, Roses and the algorithm: https://fortune.com/2024/01/18/hinge-ceo-justin-mcleod-interview-attractiveness-score-algorithm-rose-jail/
- SwipeStats, dating app statistics and "Is Hinge Plus worth it?" (2026): https://www.swipestats.io/blog/is-hinge-plus-worth-it
- Global Dating Insights, Dating Sunday 2026: https://www.globaldatinginsights.com/featured/dating-sunday-drives-annual-surge-in-app-activity-for-2026/
- Fortune (Sept 2026), apps, swipe fatigue and in-person events: https://fortune.com/2026/09/20/dating-apps-tinder-bumble-breeze-irl-events-gen-z-swipe-fatigue/
- Eastwick et al. (2007), selective vs unselective romantic desire (Psychological Science)
- Pronk & Denissen (2020), rejection mindset: https://www.psypost.org/new-research-shows-online-dating-can-cultivate-a-rejection-mindset
