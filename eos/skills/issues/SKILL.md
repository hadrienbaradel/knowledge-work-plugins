---
name: issues
description: EOS Issues and IDS process. Reference this when the user wants to add, discuss, or solve issues, or when running the issues portion of an L10 meeting.
---

# Issues (IDS)

Issues are anything impeding your team's progress — obstacles, ideas, people problems, missed metrics. The EOS process for resolving issues is called **IDS: Identify, Discuss, Solve**.

## EOS Rules for Issues

- **Identify** — State the issue clearly, at the root level (not symptoms). One sentence.
- **Discuss** — Discuss only what's needed to solve it. Stay on the real issue.
- **Solve** — Make a decision. Either resolve it with a to-do, drop it, or move it to a Rock.
- Issues should be resolved, not carried indefinitely. If an issue keeps recurring, it may need to become a Rock.

## Issue Types

- **Departmental** — Owned by one team; resolved within the team
- **Company-wide** — Affects multiple teams; brought to leadership L10

## ClickUp Structure

Issues live in the **"Issues" list** inside the **"EOS" space**.

| ClickUp field | EOS meaning | Values |
|---|---|---|
| Task name | Issue description (one sentence, root-level) | — |
| `Type` (dropdown) | Scope | Departmental, Company-wide |
| Status (ClickUp) | IDS stage | Open, In Discussion, Solved, Dropped |
| `Solved-By` (date) | When it was resolved | Date field |
| Description | Context, who raised it, meeting it appeared in | Free text |

## How to Interact

**When user says "add an issue" / "log an issue":**
- Ask for a one-sentence description of the root issue (not symptoms)
- Ask: Departmental or Company-wide?
- Create task in "Issues" list with Status = "Open"

**When user says "run IDS" / "let's work through issues":**
- Pull all Open issues from ClickUp
- For each issue (prioritize by vote/importance if possible):
  - Present the issue
  - Ask: "Ready to IDS this? (Y to discuss, D to drop, R to move to Rock)"
  - If Y: facilitate brief discussion, then ask for the solve decision
  - Record outcome: to-do assigned, dropped, or converted to Rock

**When user says "mark issue X solved":**
- Find issue (fuzzy match)
- Update Status to "Solved", set `Solved-By` to today

**When user says "show open issues":**
- Filter to Status = "Open"
- Group by Type if there are many

## IDS Facilitation (used in L10)

During the Issues portion of a Level 10 meeting:
1. Pull all Open issues, sorted by priority
2. Ask team to vote on which to tackle first (highest-impact)
3. Time-box each issue: ~5 minutes
4. For each:
   - Read the issue aloud
   - Ask "Is this the real issue?" — restate if needed
   - Discuss
   - Force a decision: to-do / drop / Rock
   - Update ClickUp immediately
5. Any unresolved issues stay Open for next week
