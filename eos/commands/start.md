---
description: Initialize the EOS workspace in ClickUp — create the EOS space, lists, and custom fields
---

# Start Command

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

One-time setup: scaffold the EOS structure in ClickUp so all other commands work correctly.

## Instructions

### 1. Check What Exists

Use ~~project tracker to check whether an "EOS" space already exists in ClickUp.

- If an "EOS" space exists: check which lists are present (Rocks, Issues, To-Dos, Scorecard)
- If nothing exists: proceed to full setup below

### 2. Create EOS Space (if missing)

Create a ClickUp space named **"EOS"**.

### 3. Create Lists (skip any that already exist)

Create the following lists inside the EOS space:

**Rocks** list — custom fields:
- `Quarter` (dropdown): Q1 2026, Q2 2026, Q3 2026, Q4 2026, Q1 2027, Q2 2027
- `Status` (dropdown): On Track, Off Track, Done

**Issues** list — custom fields:
- `Type` (dropdown): Departmental, Company-wide
- `Solved-By` (date)

**To-Dos** list — no extra custom fields needed; use built-in assignee and due date

**Scorecard** list — custom fields:
- `Goal` (number)
- `Actual` (number)
- `Week` (date)
- `Status` (dropdown): Green, Red

### 4. Orient the User

Once setup is complete (or verified), report what was created and what already existed:

```
EOS workspace ready in ClickUp:
- ✓ Rocks list (Q2 2026 active)
- ✓ Issues list
- ✓ To-Dos list
- ✓ Scorecard list

Next steps:
- /eos:rocks — add your quarterly Rocks
- /eos:scorecard — set up your weekly measurables
- /eos:l10 — run your first Level 10 meeting
```

### 5. Offer to Add Seed Data

Ask the user:

```
Would you like to add your first Rocks now?
I can walk you through setting 3–7 quarterly priorities for Q[current quarter].
```

If yes, ask for each Rock:
- What is the Rock? (one sentence, action-oriented)
- Who owns it?
- Is it On Track or do you want to flag it Off Track already?

Create each as a task in the Rocks list.

## Notes

- If any list already exists with the correct custom fields, skip creating it — do not duplicate
- If a list exists but is missing custom fields, add the missing fields only
- This command is safe to run again; it's idempotent
