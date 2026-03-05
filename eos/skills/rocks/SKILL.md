---
name: rocks
description: EOS Rocks management. Reference this when the user asks about quarterly priorities, Rocks, quarterly goals, or wants to add/update/review Rocks in ClickUp.
---

# Rocks

Rocks are the 3–7 most important things each person or team must accomplish this quarter. They are 90-day priorities, not ongoing responsibilities.

## EOS Rules for Rocks

- **3–7 per person** — more than 7 means nothing is a priority
- **One owner** — a Rock belongs to exactly one person, even if the team supports them
- **Specific and measurable** — "Launch redesigned checkout" not "improve the product"
- **90-day scope** — if it can't be done this quarter, it's not a Rock yet
- **Three statuses only:** On Track / Off Track / Done

## ClickUp Structure

Rocks live in the **"Rocks" list** inside the **"EOS" space**.

| ClickUp field | EOS meaning | Values |
|---|---|---|
| Task name | Rock description | Clear, action-oriented |
| Assignee | Rock owner | One person |
| `Quarter` (dropdown) | Which quarter | Q1, Q2, Q3, Q4 + year (e.g. "Q2 2026") |
| `Status` (dropdown) | Progress status | On Track, Off Track, Done |
| Due date | End of quarter | Mar 31 / Jun 30 / Sep 30 / Dec 31 |

## How to Interact

**When user asks "what are my Rocks" / "how are my Rocks":**
- Query the "Rocks" list in ClickUp filtered to the current quarter and current user
- Summarize by status: Done ✓, On Track →, Off Track ✗
- Highlight any Off Track Rocks prominently

**When user says "add a Rock":**
- Confirm the description, owner, and quarter
- Create task in "Rocks" list with Status = "On Track"
- Set due date to end of current quarter

**When user says "mark Rock X as off track / done":**
- Find the Rock by name (fuzzy match)
- Update the `Status` field in ClickUp

**When user says "what's off track":**
- Filter Rocks list to Status = "Off Track" for current quarter
- For each: ask if they want to discuss it in Issues

## Quarter Awareness

Always know the current quarter based on today's date:
- Jan–Mar → Q1, Apr–Jun → Q2, Jul–Sep → Q3, Oct–Dec → Q4

Filter Rocks to the current quarter by default. When explicitly asked, show other quarters.

## Rock Review (used in L10)

During a Level 10 meeting rock review:
1. Pull all Rocks for current quarter
2. Read each Rock name and owner — user responds "On Track" or "Off Track"
3. Update status in ClickUp for any that changed
4. For each Off Track Rock: ask "Do you want to add this to Issues?"
5. Report summary: X/Y Rocks on track
