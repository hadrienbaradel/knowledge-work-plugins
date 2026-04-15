---
description: Review the EOS Scorecard — pull weekly measurables, flag off-track metrics, spot trends, and feed misses into the Issues list
argument-hint: "<weekly | trends | setup>"
---

# Scorecard Review

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Review and manage the EOS Scorecard — the 5-15 weekly measurables that give leadership a pulse on the business. Replaces gut feelings with objective data.

## Usage

```
/scorecard-review weekly    — Review this week's Scorecard for L10
/scorecard-review trends    — Analyze trailing 13-week trends
/scorecard-review setup     — Build or modify the Scorecard
```

If no argument is given, ask what the user needs.

## Workflow

### Weekly: Scorecard Review for L10

See the **scorecard-tracking** skill for detailed review methodology.

#### 1. Pull Scorecard Data

Fetch all tasks from the `Weekly Scorecard` List in ~~project tracker:
- Measurable name
- Owner
- Goal (target number)
- Actual (this week's number)

Flag any measurables where the Actual field has not been updated this week.

#### 2. Calculate Status

For each measurable:
- **On Track**: Actual meets or exceeds Goal
- **Off Track**: Actual misses Goal
- For "less than" goals (e.g., churn < 2%), invert the comparison

#### 3. Present the Scorecard

```
WEEKLY SCORECARD — Week of [Date]

| Measurable          | Owner    | Goal  | Actual | Status      |
|---------------------|----------|-------|--------|-------------|
| Outbound calls      | Sarah    | 100   | 112    | ✅ On Track  |
| Demos booked        | Sarah    | 15    | 9      | ❌ Off Track |
| MQLs generated      | Mike     | 50    | 48     | ✅ On Track  |
| Revenue collected   | Lisa     | $80K  | $62K   | ❌ Off Track |
| Support tickets     | James    | < 30  | 22     | ✅ On Track  |
| Deploy frequency    | Eng Team | 4     | 5      | ✅ On Track  |

Summary: 4/6 on track (67%) — target: 80%+

⚠️ Missing updates: [list any that haven't been updated]
```

#### 4. Flag Issues

For each off-track measurable:
- Check if it was also off-track last week (and how many consecutive weeks)
- **First miss**: Note it — "One-off miss, monitoring."
- **2 consecutive misses**: "This is the second week. Consider dropping to Issues for IDS."
- **3+ consecutive misses**: "This is a trend ([X] consecutive weeks). Strongly recommend IDS."

Ask: "Which off-track items should we drop to the Issues list for the L10?"

For items dropped to Issues, create a task in the `Short-Term Issues (L10)` List:
- Title: "[Measurable] off-track — [X] consecutive weeks"
- Source: "Scorecard"
- Priority: Based on consecutive weeks and severity

### Trends: 13-Week Analysis

#### 1. Pull Historical Data

Fetch the last 13 weeks of Scorecard data from ~~project tracker. If historical data is tracked via subtasks, comments, or a separate tracking method, pull from that source.

If 13 weeks of data isn't available, work with whatever history exists and note the limitation.

#### 2. Analyze Patterns

For each measurable, identify the pattern. See the **scorecard-tracking** skill for the full trend analysis framework:

| Pattern | What It Means |
|---------|--------------|
| Declining 4+ weeks | Systemic issue — needs IDS |
| Volatile (big swings) | Process inconsistency — investigate |
| Consistently above goal | Goal may be too easy — consider raising |
| Consistently below goal | Goal unrealistic OR execution gap |
| Flat at goal | Good — verify it's real data |
| Step change (sudden shift) | Something changed — identify what |

#### 3. Present Trend Analysis

```
SCORECARD TREND ANALYSIS — [Quarter] (Weeks 1-[X])

🔴 Needs Attention:
- [Measurable]: Below goal [X] of [Y] weeks, [pattern description]
  Possible root causes: [suggestions based on correlated metrics]

🟡 Watch:
- [Measurable]: [pattern description]

🟢 Strong:
- [Measurable]: Above goal [X] of [Y] weeks, [trend direction]

Correlations:
- [Measurable A] and [Measurable B] appear correlated — [explanation]

Recommendations:
1. IDS "[Measurable]" — it's the leading indicator driving [lagging metric]
2. Consider raising the goal for "[Measurable]" — consistently beating it
3. Investigate process for "[Measurable]" — too volatile to be reliable
```

### Setup: Build or Modify the Scorecard

See the **scorecard-tracking** skill for detailed guidance on choosing measurables.

#### 1. Assess Current State

If a Scorecard already exists:
- Pull the current measurables
- Ask: "What's working? What's not? Any measurables to add, remove, or adjust?"

If building from scratch:
- Ask about the leadership team and their departments
- Ask about the company's key business metrics and goals

#### 2. Guide Measurable Selection

For each department/function, help choose 1-3 measurables:
- Prioritize **leading indicators** (activities you control) over lagging indicators (outcomes)
- Each measurable must be updatable weekly
- Each needs one owner and a clear goal

Walk through each department:
- "For Sales: What weekly activity best predicts revenue? Calls? Demos? Proposals?"
- "For Marketing: What leading indicator predicts pipeline? MQLs? Content published?"
- Continue for all departments

#### 3. Set Goals

For each measurable:
- "What's the current baseline? (What's the average over the last month?)"
- "What's the target? (Ambitious but achievable — should hit 80%+ of weeks)"
- "Is this a 'greater than' or 'less than' goal?"

#### 4. Create in ClickUp

For each measurable, create a task in the `Weekly Scorecard` List:
- Title: Measurable name
- Assignee: Owner
- Custom fields: Goal, Category
- Description: How to calculate this number, where to find the data

Present the completed Scorecard:
```
Scorecard Setup Complete ✓

| # | Measurable | Owner | Goal | Type | Category |
|---|-----------|-------|------|------|----------|
| 1 | [Name] | [Owner] | [Goal] | Leading | [Category] |
...

Total: [X] measurables ([Y]% leading, [Z]% lagging)
Target mix: 70% leading, 30% lagging

Owners: Remind your team to update actuals every [day] before the L10.
```

## Notes

- The Scorecard should have 5-15 measurables. Fewer than 5 misses blind spots; more than 15 can't be reviewed in 5 minutes.
- Don't change goals mid-quarter. If a goal is consistently missed, IDS the root cause — don't lower the bar.
- Missing data is a problem. If owners aren't updating, make "update Scorecard by [day]" a recurring To-Do.
- See the **scorecard-tracking** skill for common mistakes and advanced analysis techniques.
