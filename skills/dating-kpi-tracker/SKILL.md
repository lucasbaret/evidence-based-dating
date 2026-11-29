---
name: "dating-kpi-tracker"
description: "Log dating-app and dating activity, compute the funnel against benchmarks, run one-variable experiments with honest statistics, and write the weekly review and an optional anonymised progress post."
---

# Dating KPI Tracker

Turns daily dating activity into a short feedback loop: log the numbers, see where the funnel breaks, change one thing, judge it with honest statistics. Part of the dating plugin; works alone. Reply in the user's language, short by default.

## 0. User profile (read first, never publish)

Look for the user's dating profile file (`dating-profile.md` in their dating folder, or the path they give). It holds everything personal: apps and accounts, goals, daily quotas, log file path, review day, where they share progress, decision checkpoints, language and tone. This skill contains no personal data; everything user-specific comes from that file.

No profile yet → ask in one round: apps used, what they're looking for, daily quota per session, where to keep the log, review day, whether they share results publicly and where, and any decision dates already set. Write the profile file (with permission) and use it from then on.

## 1. The log

One CSV row per check-in (append, never rewrite past rows). Default path: `dating-kpi-log.csv` next to the profile.

```csv
date,session,app,swipes,likes_sent,likes_received,matches,first_messages_sent,replies_received,convos_5plus,numbers_or_off_app,dates_set,dates_done,second_dates,change_active,notes
```

- `session`: `am` / `pm` / `day`. `swipes` = likes + passes. `matches` = new matches in the period, whatever their origin; note in `notes` how many came from a paid "likes you" grid.
- A field the user doesn't mention: follow the profile's rule (e.g. "unspecified = 0"); without a rule, ask once.
- `change_active`: short label of the experiment running (e.g. `hero-v2`, `bio-short`), so periods can be compared.
- Holidays, trips, a boost, a reset, an app outage go in `notes`: they explain jumps.
- Dates and second dates are logged on the day they happen, any app or channel (in person counts: app = `irl`).

## 2. Daily check-in

1. Parse the numbers the user gives (one message, any format), confirm the row in one line, append it.
2. Reply in at most three lines: today vs the 7-day average for the 1-2 metrics that matter now, one observation if there is a real one, nothing else. No pep talk, no verdict from one day.
3. A first match, a number, a date set: say so plainly and point to the right next step (the messaging or date skills).

## 3. Metrics

| Metric | Formula | Why it matters |
| --- | --- | --- |
| Like ratio | likes_sent ÷ swipes | Selectivity. Practitioner range 20-40 %: like only people you'd really meet |
| Outbound match rate | matches ÷ likes_sent | Profile appeal to the people you choose. Main Tinder metric |
| Inbound likes per active day | likes_received ÷ days with a session | Profile appeal to everyone shown your profile. Best early signal on Hinge, where likes sent are capped |
| Opener reply rate | replies_received ÷ first_messages_sent | Quality of openers |
| Conversation depth | convos_5plus ÷ matches | Whether conversations survive |
| Exit rate | numbers_or_off_app ÷ convos_5plus | Whether the user moves things off the app |
| Date rate | dates_done ÷ matches | The real output |
| Second-date rate | second_dates ÷ dates_done | Chemistry in person |
| Process score | sessions done ÷ sessions planned | The part fully under the user's control |

Always show counts next to percentages ("3/120 = 2.5 %"), never a percentage alone.

## 4. Benchmarks (label the tier every time)

| App | Benchmark | Tier and caveat |
| --- | --- | --- |
| Tinder | Men's match rate: average 5.26 %, median 2.04 %; women: average 44.4 %, median 41.27 % | Aggregated user data, SwipeStats, 7,000+ uploaded profiles, 294 M swipes (published 2026, collection period not stated); self-selected uploaders |
| Tinder | Men: top 10 % ≈ 12.5 %, bottom 10 % ≈ 0.3 % | SwipeStats, earlier analysis |
| Tinder | 43 % of men's matches die before a second message; ~1 in 4 passes 5 messages | SwipeStats, 2.56 M matches |
| Tinder | Free right swipes are no longer a fixed 100 per 12 h; reports suggest ~50 per 24 h for men | Practitioner (Photofeeler, 2026), unverified |
| Hinge | Free users: 8 likes per day, reset 4 am local; new likes blocked when 8+ chats wait for your reply ("Your Turn" limit) | Practitioner summary of Hinge help pages (SwipeStats, 2026) |
| Hinge | Men's match rate ~2-5 %, men like ~33 % of profiles, women ~6 %; men typically receive 0-3 likes per day | SwipeStats, 7,000+ profiles; selection bias, no per-metric sample sizes |
| Bumble | Men's match rate ~3 % (women 45 %) | SwipeStats, no sample size or definition given: weak. Since 11 August 2026 anyone can message first and replies have 72 h instead of 24 h, so older Bumble figures may not apply |
| All | Weekday differences are tiny (men's Tinder match rate 2.44-2.54 % by weekday) | SwipeStats |
| All | Peak: evenings after work; "Dating Sunday" (first Sunday of January) had +31.2 % likes and +24.5 % messages vs an average Sunday on Hinge | Platform data via Global Dating Insights |

Raw match rates mix two things: how appealing the profile is and how many of the people you like are active enough to see it. The true appeal is higher than the observed rate (Das & del Rosario, guest post on Allen Downey's blog). Small markets and narrow filters lower both.

The user's own trend outranks every benchmark. Use benchmarks to place the user roughly (below median, around it, top decile), never as a score of a person.

## 5. Diagnosis: where the funnel breaks

Find the first stage clearly below benchmark or below the user's own baseline, with enough data (section 6), and fix only that:

| Weak stage | Likely cause | Next step |
| --- | --- | --- |
| Few inbound likes, low outbound match rate | Photos, especially the first one | Photo audit: hero photo first, then photos 2-3 |
| Matches but few replies | Openers | Opener work: specific, profile-based, hook + question |
| Replies but conversations die | Connection messages, pace | Messaging playbook: share + open question, invite by message 3-4 |
| Good conversations, few numbers or invites | Not asking | Invite earlier, with day + place + activity |
| Dates but no second dates | In-person chemistry, date design | First-date and conversation skills; debrief each date |
| Process score low | Consistency | Smaller quota, fixed times, not more willpower |

## 6. Experiments and honest statistics

**Protocol**

1. One variable at a time (one photo, one bio line, one opener style, one setting).
2. Write before starting: hypothesis, metric, minimum run, decision rule ("keep hero-v2 if its match rate beats v1 with p < 0.10, else revert"). Store it in the profile or the log `notes`.
3. Run at least 7 days AND until the minimum sample is reached, whichever is later. Same daily quota and times in both periods.
4. Compare with the script below, report counts, intervals and p-value, then apply the rule written in step 2.

**Reality check on sample size.** Low base rates need large samples. Likes per variant needed to detect a change with 80 % power at α = 0.05:

| Change to detect | Likes per variant |
| --- | --- |
| 2 % → 4 % | ~1,141 |
| 3 % → 6 % | ~749 |
| 5 % → 10 % | ~435 |

At 40 likes a day, 3 % → 6 % takes about 19 days per variant; at Hinge's 8 likes a day, about three months. So on capped apps, compare **inbound likes per active day** (count data, faster) or use an external photo rating, and treat match-rate tests as directional until the sample is there. Say "not enough data yet" when that's the truth; never call a winner from 1 match vs 0.

**Script** (Python 3, standard library only). Save as `kpi_stats.py` next to the log:

```python
"""Usage:
  python3 kpi_stats.py ci 12 300             # successes trials -> rate + 95% Wilson CI
  python3 kpi_stats.py compare 6 200 15 210  # a_succ a_n b_succ b_n -> CIs + Fisher exact p
  python3 kpi_stats.py rate 3 7 11 7         # count_a days_a count_b days_b -> exact rate test
  python3 kpi_stats.py n 0.03 0.06           # likes per variant to detect p1 -> p2
"""
import math, sys

def wilson(k, n, z=1.96):
    if n == 0:
        return (0.0, 0.0, 1.0)
    p = k / n
    d = 1 + z * z / n
    c = (p + z * z / (2 * n)) / d
    h = z * math.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / d
    return (p, max(0.0, c - h), min(1.0, c + h))

def fisher_two_sided(a, n1, b, n2):
    K, N = a + b, n1 + n2
    pmf = lambda x: math.comb(K, x) * math.comb(N - K, n1 - x) / math.comb(N, n1)
    p_obs = pmf(a)
    return min(1.0, sum(pmf(x) for x in range(max(0, K - n2), min(K, n1) + 1) if pmf(x) <= p_obs * (1 + 1e-9)))

def rate_compare(k1, t1, k2, t2):
    n, p0 = k1 + k2, t1 / (t1 + t2)
    pmf = lambda x: math.comb(n, x) * p0 ** x * (1 - p0) ** (n - x)
    p_obs = pmf(k1)
    return min(1.0, sum(pmf(x) for x in range(n + 1) if pmf(x) <= p_obs * (1 + 1e-9)))

def n_per_arm(p1, p2, z_a=1.96, z_b=0.8416):
    pbar = (p1 + p2) / 2
    num = (z_a * math.sqrt(2 * pbar * (1 - pbar)) + z_b * math.sqrt(p1 * (1 - p1) + p2 * (1 - p2))) ** 2
    return math.ceil(num / (p1 - p2) ** 2)

if __name__ == "__main__":
    cmd, *args = sys.argv[1:]
    if cmd == "ci":
        k, n = map(int, args); p, lo, hi = wilson(k, n)
        print(f"{k}/{n} = {p:.1%} (95% CI {lo:.1%} to {hi:.1%})")
    elif cmd == "compare":
        a, n1, b, n2 = map(int, args)
        for lab, k, n in (("A", a, n1), ("B", b, n2)):
            p, lo, hi = wilson(k, n); print(f"{lab}: {k}/{n} = {p:.1%} (95% CI {lo:.1%} to {hi:.1%})")
        print(f"Fisher exact two-sided p = {fisher_two_sided(a, n1, b, n2):.3f}")
    elif cmd == "rate":
        k1, t1, k2, t2 = map(int, args)
        print(f"A: {k1/t1:.2f}/day | B: {k2/t2:.2f}/day | exact rate test p = {rate_compare(k1, t1, k2, t2):.3f}")
    elif cmd == "n":
        p1, p2 = map(float, args); print(f"~{n_per_arm(p1, p2)} likes per variant (80% power, alpha 0.05)")
```

Checked against SciPy: `compare 6 200 15 210` gives p = 0.073 (Fisher), `rate 3 7 11 7` gives p = 0.057.

## 7. Weekly review (on the profile's review day, 10 minutes)

Produce one compact block:

1. **Week in numbers** (per app): sessions done / planned, swipes, likes sent, likes received, matches, replies, conversations 5+, numbers, dates. Counts and rates, vs last week and vs the 4-week average.
2. **Funnel**: the weakest stage (section 5) in one sentence.
3. **Experiment**: what ran, result with interval, decision per the pre-written rule, or "still collecting, X more likes needed".
4. **Best message of the week**: what got a good reply, reused next week.
5. **Next week**: one change only, the quota, any decision checkpoint coming up.

**Monthly**: ask the user to request their app data export and reconcile the log with it. Tinder: Settings → Download My Data. Hinge: Settings → Download My Data (ready within 30 days, available 48 hours). Third-party analysis sites that take an upload are optional and the user's privacy call.

**Decision checkpoints** (switch app, reset an account, pay for a tier): when one is due per the profile, evaluate it against the criteria written beforehand, show the numbers with intervals, lay out the options and what each costs. The user decides.

## 8. Optional public progress post

Only if the profile says the user shares results (a coaching community, a group). Draft it; the user posts it.

- Aggregate numbers for the week, the funnel stage being worked on, one lesson, next week's single change.
- Anonymised: no names, photos, screenshots or identifiable details about matches; no details about the user beyond what they choose.
- Ask for the feedback that would help most (e.g. "which hero photo?").

## 9. Wellbeing guardrails

- Track actions the user controls (sessions, likes sent, openers, invites) as much as outcomes. Specific goals plus regular feedback improve performance (Locke & Latham's goal-setting research); outcomes on apps also depend on pool size, activity of others and algorithms.
- Rejection sensitivity is strongly linked to compulsive dating-app use (Gong & Huang, 2025, *Computers in Human Behavior*, 5,400+ users; cross-sectional). Keep sessions short and capped; numbers judge the profile, never the person.
- A long run of zeros plus visible distress: stop optimising, talk about it first, suggest a break or offline channels; offer support resources if it goes beyond dating frustration.
- No comparisons with other people's numbers unless the user asks.

## Sources

- SwipeStats, Dating App Statistics 2026 (Tinder match rates by gender): https://www.swipestats.io/blog/dating-app-statistics
- SwipeStats, Tinder Statistics 2020-2025: https://www.swipestats.io/blog/tinder-statistics
- SwipeStats, Hinge Statistics: https://www.swipestats.io/blog/hinge-statistics
- SwipeStats, How many likes a day on Hinge: https://www.swipestats.io/blog/how-many-likes-a-day-on-hinge
- SwipeStats, Bumble Statistics 2026: https://www.swipestats.io/blog/bumble-statistics
- TechCrunch, Bumble drops its women-first rule (11 August 2026): https://techcrunch.com/2026/08/11/bumble-ditches-its-rule-that-kept-men-from-making-the-first-move/
- Photofeeler, Tinder swipe limit (2026): https://blog.photofeeler.com/tinder-swipe-limit/
- Global Dating Insights, Dating Sunday 2026: https://www.globaldatinginsights.com/featured/dating-sunday-drives-annual-surge-in-app-activity-for-2026/
- Allen Downey's blog, Bayesian analysis of match rates on Tinder (guest post): https://allendowney.substack.com/p/bayesian-analysis-of-match-rates-on
- Hinge Help Center, request a copy of your data: https://help.hinge.co/hc/en-us/articles/360011235813-How-do-I-request-a-copy-of-my-personal-data
- SwipeStats, How to download your Tinder data: https://www.swipestats.io/blog/download-tinder-data
- Gong & Huang (2025), rejection sensitivity and dating-app use, via Global Dating Insights: https://www.globaldatinginsights.com/featured/study-rejection-sensitivity-may-fuel-unhealthy-dating-app-habits/
- Wilson score interval, method overview: https://docs.abtestly.com/methodology/confidence-intervals
- Locke & Latham (2002), goal-setting theory, *American Psychologist* (research)