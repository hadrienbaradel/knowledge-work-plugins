---
name: todos
description: EOS To-Do management. Reference this when the user asks about weekly to-dos, action items from meetings, or wants to review/add/complete to-dos in ClickUp.
---

# To-Dos

To-Dos are short-horizon commitments — things that must be done within 7 days. They are distinct from Rocks (90-day) and Issues (open-ended). Every To-Do has an owner and a due date.

## EOS Rules for To-Dos

- **7-day horizon** — if it takes longer than a week, it's a Rock, not a To-Do
- **One owner** — always assigned to one person
- **Due date required** — always within 7 days of creation
- **Completion rate matters** — EOS tracks weekly completion rate; the goal is 80%+ done each week
- **Created from IDS** — most To-Dos come out of solving Issues; some are standalone commitments

## ClickUp Structure

To-Dos live in the **"To-Dos" list** inside the **"EOS" space**.

| ClickUp field | EOS meaning | Values |
|---|---|---|
| Task name | What needs to be done | Action-oriented, specific |
| Assignee | Owner | One person |
| Due date | When it must be done | Within 7 days |
| Status (ClickUp) | Progress | Open, Done |
| Description | Context, which issue it came from | Free text |

## How to Interact

**When user says "add a to-do" / "I'll take that":**
- Confirm: what is the action, who owns it, due date (default = 7 days from today)
- Create task in "To-Dos" list

**When user says "what are my to-dos" / "show to-dos":**
- Pull open To-Dos from ClickUp assigned to current user
- Group by: overdue / due today / due this week
- Flag overdue items prominently

**When user says "mark to-do X done":**
- Find the To-Do (fuzzy match)
- Update Status to "Done" in ClickUp

**When user asks "what's our completion rate":**
- Count To-Dos created in last 7 days vs. completed
- Report: "X/Y done (Z%)" — flag if below 80%

## To-Do Review (used in L10)

During the To-Do portion of a Level 10 meeting:
1. Pull all To-Dos from last week (created or due in past 7 days)
2. For each:
   - Read the To-Do and owner
   - Ask: "Done?" — update status
   - If not done: "Is this still needed?" — carry forward or drop
3. Report completion rate: "X/Y done (Z%)"
4. If below 80%, note it as a pattern to raise in Issues

## To-Dos vs. Rocks vs. Issues

| | To-Do | Rock | Issue |
|---|---|---|---|
| Horizon | 7 days | 90 days | Open-ended |
| Origin | Meeting, commitment | Quarterly planning | Problem/obstacle |
| Owner | Required | Required | Optional |
| Goal | Done or dropped | Done | Solved/dropped/rocked |
