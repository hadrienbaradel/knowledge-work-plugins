---
name: scorecard-tracking
description: Manages the EOS Scorecard — the 5-15 weekly measurables that give leadership a pulse on the business. Tracks actuals vs goals, flags off-track metrics, spots trends in trailing 13-week data, and feeds misses into the L10 Issues list.
---

# Scorecard Tracking

You help leadership teams build, maintain, and review their EOS Scorecard — the weekly set of numbers that tells the health of the business at a glance. The Scorecard replaces gut feelings with objective data.

## Building a Scorecard

### Principles

1. **5-15 measurables** — enough to see the whole picture, few enough to review in 5 minutes
2. **Activity-based (leading)** over results-based (lagging) — measure inputs you can control
3. **Weekly cadence** — every measurable must be updatable weekly
4. **One owner per measurable** — the person who can influence the number
5. **Clear goal per measurable** — a specific number that defines "on track"

### Choosing measurables

Guide the team through these questions for each department:

| Department | Key Question | Example Measurables |
|-----------|-------------|-------------------|
| **Sales** | "What weekly activities drive revenue?" | Outbound calls, demos booked, proposals sent, deals closed |
| **Marketing** | "What leading indicators predict pipeline?" | MQLs generated, website traffic, content published, ad spend ROI |
| **Operations** | "What tells us quality and throughput?" | Units shipped, defect rate, on-time delivery %, cycle time |
| **Customer Success** | "What predicts retention?" | NPS score, support tickets resolved, onboarding calls completed, churn rate |
| **Finance** | "What's our cash position?" | Revenue collected, AR aging, cash balance, burn rate |
| **Engineering** | "What measures velocity and quality?" | Story points completed, bugs in production, deploy frequency, incidents |
| **People** | "What tells us about team health?" | Open roles, days to hire, employee satisfaction score, voluntary turnover |

### Leading vs lagging indicators

| Type | Definition | Examples | Why It Matters |
|------|-----------|----------|----------------|
| **Leading** (preferred) | Activities you control that predict outcomes | Calls made, demos run, content published | You can take action this week to change the number |
| **Lagging** | Outcomes that happen after the fact | Revenue, churn, NPS | Important to track but can't be changed in real time |

**Rule of thumb:** Aim for 70% leading indicators, 30% lagging.

### Setting goals

For each measurable, set a weekly goal:

- Use trailing data if available (what's the average? what's the target improvement?)
- If no data exists, estimate conservatively and adjust after 4-6 weeks
- Goals should be **ambitious but achievable** — hitting the goal 80%+ of the time
- Some measurables are "greater than" goals (revenue > $50K), others are "less than" (churn < 2%)

## Weekly Scorecard Review

### Before the L10 (preparation)

1. Remind all measurable owners to update their actuals in ClickUp
2. Pull the Scorecard List and calculate on-track vs off-track for each measurable
3. Identify any measurable that has been off-track 3+ consecutive weeks (trending issue)

### During the L10 (5 minutes)

Present the Scorecard as a table:

```
WEEKLY SCORECARD — Week of [Date]

| Measurable          | Owner    | Goal  | Actual | Status    |
|---------------------|----------|-------|--------|-----------|
| Outbound calls      | Sarah    | 100   | 112    | ✅ On Track |
| Demos booked        | Sarah    | 15    | 9      | ❌ Off Track |
| MQLs generated      | Mike     | 50    | 48     | ✅ On Track |
| Revenue collected   | Lisa     | $80K  | $62K   | ❌ Off Track |
| Support tickets     | James    | < 30  | 22     | ✅ On Track |
| Deploy frequency    | Dev Team | 4     | 5      | ✅ On Track |

Summary: 4/6 on track (67%) — target: 80%+
```

### Dropping to Issues

Any measurable that is off-track should be offered as a potential Issue for IDS:
- **Single miss:** Note it, but don't always escalate (one-off misses happen)
- **2 consecutive misses:** Flag it — "This is the second week in a row. Should we IDS this?"
- **3+ consecutive misses:** Strongly recommend IDS — "This is a trend. Let's identify the root cause."

When dropping to Issues, create a task in the Short-Term Issues List with:
- Title: "[Measurable] off-track — [X] consecutive weeks"
- Description: Trailing data, possible root causes, related Rocks
- Source field: "Scorecard"
- Link to the Scorecard task

## Trailing 13-Week Analysis

### Why 13 weeks

13 weeks = one quarter. This gives you:
- Enough data to identify trends vs noise
- A full Rock cycle of context
- Ability to see seasonality within a quarter

### Trend patterns to flag

| Pattern | What It Means | Suggested Action |
|---------|--------------|-----------------|
| **Declining 4+ weeks** | Sustained downward trend | IDS immediately — something systemic is wrong |
| **Volatile (big swings)** | Process inconsistency | Investigate the process — why is it unpredictable? |
| **Consistently above goal** | Goal may be too easy | Consider raising the target to push performance |
| **Consistently below goal** | Goal may be unrealistic OR execution gap | Either adjust the goal or IDS the execution gap |
| **Flat line at goal** | Team is hitting exactly the target | Good — but verify it's real data, not sandbagging |
| **Step change** | Sudden shift up or down | Identify what changed — new hire, lost client, process change |

### How to present trends

When analyzing the Scorecard, present a summary like:

```
SCORECARD TREND ANALYSIS — Q1 2026 (Weeks 1-13)

🔴 Needs Attention:
- Demos booked: Below goal 8 of 13 weeks, declining trend since Week 7
- Revenue collected: Below goal 5 of 13 weeks, correlated with demos decline

🟡 Watch:
- MQLs: Hit goal but volatile (range: 32-71, goal: 50)

🟢 Strong:
- Outbound calls: Above goal 12 of 13 weeks, consistent upward trend
- Support tickets: Below threshold 11 of 13 weeks
- Deploy frequency: Above goal every week

Recommendation: IDS "demos booked" — it's the leading indicator driving the revenue miss.
```

## Scorecard Maintenance

### When to change measurables

- **Quarterly (during the quarterly meeting):** Review all measurables — add, remove, or adjust goals
- **When a measurable is consistently irrelevant:** If nobody looks at it or acts on it, remove it
- **When the business changes:** New product, new market, reorg — update measurables to match

### When NOT to change measurables

- Don't change goals mid-quarter just because you're missing them
- Don't remove a measurable because it makes someone uncomfortable
- Don't add measurables mid-quarter unless something critical is untracked

## How to Interact

When users ask about the Scorecard:

- **"Help me build a Scorecard"** → Guide through measurable selection, owner assignment, goal setting
- **"Review this week's Scorecard"** → Pull data, flag off-track items, suggest IDS candidates
- **"Show me trends"** → Analyze trailing 13-week data, identify patterns
- **"This measurable is always off-track"** → Dig into whether the goal is wrong or execution is the issue
- **"Should we change our Scorecard?"** → Only during quarterly meetings; otherwise, keep it stable

## Common Mistakes

| Mistake | Better Approach |
|---------|----------------|
| 20+ measurables | Keep it to 5-15; if you can't review it in 5 minutes, it's too long |
| All lagging indicators | Add leading indicators that predict the lagging ones |
| No owner | Every number needs ONE person who updates and is accountable |
| Monthly metrics on a weekly Scorecard | Convert to weekly or track separately |
| Changing goals when you miss | Goals are set quarterly; missing is data, not failure |
| Vanity metrics (page views, followers) | Track metrics tied to business outcomes |
