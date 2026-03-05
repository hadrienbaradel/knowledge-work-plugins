---
name: scorecard
description: EOS Scorecard management. Reference this when the user asks about weekly metrics, measurables, scorecard status, or wants to enter actuals for this week.
---

# Scorecard

The Scorecard is a set of 5–15 weekly measurables that give leadership a pulse on the business. Unlike lagging indicators (revenue last month), Scorecard metrics are **leading indicators** — activity metrics that predict outcomes.

## EOS Rules for Scorecard

- **5–15 measurables** — fewer is better; each one must matter
- **Weekly cadence** — entered every week, reviewed every L10
- **Leading indicators only** — e.g. "calls made" not "revenue closed"
- **One owner per measurable** — the person responsible for hitting the goal
- **Goal vs. Actual** — each measurable has a weekly target; actual is entered each week
- **Green / Red** — Green = actual met or exceeded goal; Red = actual missed goal
- **No yellow** — EOS deliberately avoids ambiguity; it's either on track or it isn't

## ClickUp Structure

Scorecard metrics live in the **"Scorecard" list** inside the **"EOS" space**.

Each task = one measurable for one week.

| ClickUp field | EOS meaning | Values |
|---|---|---|
| Task name | Measurable name | e.g. "Sales calls made — Week of Mar 3" |
| Assignee | Metric owner | One person |
| `Goal` (number) | Weekly target | e.g. 20 |
| `Actual` (number) | This week's result | e.g. 17 |
| `Week` (date) | Week start date | Monday of the reporting week |
| `Status` (dropdown) | Green or Red | Green, Red |

## How to Interact

**When user says "enter scorecard" / "update scorecard":**
- Pull all distinct measurables (unique task names without week suffix)
- For each measurable: ask "What was [measurable] this week?"
- Create a new Scorecard task for this week with Goal, Actual, and computed Status
- Show summary: Green ✓ / Red ✗ per measurable

**When user says "show scorecard" / "how's our scorecard":**
- Pull Scorecard tasks for the current week
- Display as a table: Measurable | Owner | Goal | Actual | Status
- Highlight Red items

**When user says "add a measurable":**
- Ask: name, owner, weekly goal
- Note it for inclusion next time actuals are entered

**When user asks "scorecard trends":**
- Pull last 4 weeks of Scorecard tasks for each measurable
- Show trend: Green/Red per week (e.g. G G R G)
- Flag any measurable that has been Red 2+ weeks in a row → suggest adding to Issues

## Scorecard Review (used in L10)

During the Scorecard portion of a Level 10 meeting:
1. Pull this week's Scorecard tasks (or prompt entry if not yet entered)
2. Read each measurable with owner, goal, actual, and status
3. For each Red: ask "Do you want to add this to Issues?"
4. Do not discuss Red items in depth — that's what Issues are for
5. Keep the review to ~5 minutes total
