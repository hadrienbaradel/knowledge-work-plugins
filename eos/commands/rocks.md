---
description: Review and update quarterly Rocks in ClickUp
argument-hint: "[--add | --quarter Q2 2026]"
---

# Rocks Command

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Review all Rocks for the current quarter, surface Off Track items, and add or update Rocks as needed.

## Usage

```
/eos:rocks
/eos:rocks --add
/eos:rocks --quarter Q3 2026
```

## Instructions

### 1. Load Rocks

Query ~~project tracker for all tasks in the **"Rocks"** list filtered to the current quarter (or the quarter specified with `--quarter`).

If no Rocks exist for the current quarter, skip to the "Add Rocks" step.

### 2. Display Rock Summary

Show a table:

```
Q2 2026 Rocks

✓ Done       Launch redesigned checkout (Sarah)
→ On Track   Close $2M ARR (Marcus)
→ On Track   Hire VP of Sales (Jamie)
✗ Off Track  Complete SOC 2 audit (Devon)
✗ Off Track  Ship mobile app v2 (Alex)

2/5 On Track or Done
```

### 3. Handle Off Track Rocks

For each Off Track Rock:

```
✗ "Complete SOC 2 audit" (Devon) is Off Track.
   → Add to Issues for this week's L10? (y/n)
   → Update status? (On Track / Done / keep Off Track)
```

If user says yes to adding to Issues: create a task in the Issues list: "Rock Off Track: [rock name]"

### 4. Update Status

If the user wants to update any Rock status:
- Find the task in ClickUp by name (fuzzy match)
- Update the `Status` custom field

### 5. Add Rocks (if `--add` or prompted)

EOS recommends 3–7 Rocks per person per quarter. If the user has fewer than 3, prompt:

```
You have X Rocks for Q[N] [year]. EOS recommends 3–7.
Would you like to add more?
```

For each new Rock:
- Ask for description, owner
- Default status: On Track
- Create in ClickUp with current quarter and end-of-quarter due date

### 6. Report

```
Rocks update complete:
- 2 updated (1 marked Done, 1 flagged Off Track)
- 1 added
- 2 issues created from Off Track Rocks
```

## Notes

- Quarter-end due dates: Q1 = Mar 31, Q2 = Jun 30, Q3 = Sep 30, Q4 = Dec 31
- Never auto-update statuses without user confirmation
- Rocks are personal — always show who owns each one
