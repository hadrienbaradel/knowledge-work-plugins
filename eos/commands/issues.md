---
description: Run the IDS process on open Issues in ClickUp
argument-hint: "[--add]"
---

# Issues Command

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Work through open Issues using the EOS IDS process: Identify, Discuss, Solve.

## Usage

```
/eos:issues
/eos:issues --add
```

## Instructions

### 1. Load Open Issues

Query ~~project tracker for all tasks in the **"Issues"** list with Status = "Open".

If no open issues, report:
```
No open issues.
Use /eos:issues --add to log a new one.
```

### 2. Prioritize Issues

If there are 3+ open issues, ask the user to prioritize:

```
You have X open issues. Which do you want to tackle first?
1. [Issue A]
2. [Issue B]
3. [Issue C]
...

Enter numbers in priority order, or press Enter to go in order listed.
```

### 3. Run IDS on Each Issue

For each issue, in priority order:

**Identify phase:**
```
Issue: "[issue name]"
Type: [Departmental / Company-wide]

Is this the real issue, or is there a deeper root cause?
(Restate if needed before we discuss)
```

Allow the user to restate or confirm the issue.

**Discuss phase:**
```
Discuss: What's causing this? (Keep it brief — stay on the root cause)
```

Let the user type their discussion notes. Summarize back in 1–2 sentences.

**Solve phase:**
```
Solve: What's the decision?
  T - Create a To-Do (who will do what by when?)
  R - Make it a Rock (add to next quarter's priorities)
  D - Drop it (not worth solving now)
```

Based on the user's choice:
- **T**: Ask for owner and due date, create task in "To-Dos" list, update Issue status to "Solved", set Solved-By to today
- **R**: Ask which quarter, create Rock in "Rocks" list, update Issue status to "Solved"
- **D**: Update Issue status to "Dropped"

### 4. Add New Issue (if `--add` or prompted)

```
What's the issue? (One sentence, root-level — not a symptom)
Type: Departmental or Company-wide?
```

Create task in Issues list with Status = "Open".

### 5. Report

```
IDS complete:
- 3 issues tackled
  - 2 solved with to-dos
  - 1 converted to Rock (Q3 2026)
- 1 issue remaining (Open)
- 0 dropped
```

## Notes

- Do not spend more than ~5 minutes per issue in a meeting context
- Issues that keep recurring despite being "solved" are symptoms of a systemic Rock
- Departmental issues should be resolved by the team that owns them, not escalated by default
