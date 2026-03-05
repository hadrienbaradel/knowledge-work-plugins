---
description: Review and enter weekly Scorecard actuals in ClickUp
argument-hint: "[--enter | --trends]"
---

# Scorecard Command

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Review this week's Scorecard, enter actuals, and see Green/Red status per measurable.

## Usage

```
/eos:scorecard
/eos:scorecard --enter
/eos:scorecard --trends
```

## Instructions

### 1. Determine Week

The current Scorecard week runs Monday–Sunday. Default to the current week. If it's Monday and actuals haven't been entered, default to the previous week.

### 2. Check if Actuals Entered

Query ~~project tracker for Scorecard tasks where `Week` = current week start date.

- If actuals exist: go to Display Summary
- If not entered yet: go to Enter Actuals

### 3. Enter Actuals (`--enter` or when no actuals found)

Pull the list of distinct measurables from past Scorecard entries.

If this is the first week (no past entries), ask the user to define measurables:
```
No measurables set up yet. Let's define your Scorecard.
For each measurable, I need: name, owner, weekly goal.

Example: "Sales calls made" — owned by Marcus — goal: 20/week
```

For each measurable, ask for the actual:
```
Scorecard — Week of [Mon date]

1. Sales calls made (Marcus) — Goal: 20
   → Actual this week?

2. Support tickets closed (Jamie) — Goal: 50
   → Actual this week?
```

For each response:
- Compute status: Actual ≥ Goal → Green, Actual < Goal → Red
- Create a Scorecard task in ClickUp:
  - Name: "[measurable] — Week of [date]"
  - Assignee: measurable owner
  - `Goal`, `Actual`, `Week`, `Status` fields set

### 4. Display Summary

Show the scorecard table for the selected week:

```
Scorecard — Week of Mar 3, 2026

✓ Green  Sales calls made      Marcus   Goal: 20   Actual: 23
✓ Green  Proposals sent        Sarah    Goal: 5    Actual: 5
✗ Red    Support tickets closed Jamie    Goal: 50   Actual: 38
✗ Red    NPS score             Devon    Goal: 8.5  Actual: 7.9
✓ Green  Uptime %              Alex     Goal: 99.9 Actual: 99.95

3/5 Green
```

### 5. Handle Red Items

For each Red measurable:
```
✗ "Support tickets closed" is Red (38 vs. goal of 50).
   → Add to Issues? (y/n)
```

If yes: create an Issue task — "Scorecard Red: [measurable name] — [actual] vs goal [goal]"

### 6. Trends (`--trends`)

Pull last 4 weeks of Scorecard data. For each measurable, show trend:

```
Scorecard Trends (last 4 weeks)

Sales calls made      G  G  G  G  ← Consistent
Support tickets       G  R  R  R  ← Deteriorating — consider raising as Issue
NPS score             R  G  G  R  ← Inconsistent
```

Flag any measurable Red 2+ consecutive weeks.

## Notes

- Never auto-enter actuals — always ask the user
- Green/Red is binary — no partial credit, no yellow
- Scorecard measures activity (leading), not outcomes (lagging)
