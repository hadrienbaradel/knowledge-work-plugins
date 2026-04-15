---
description: Run a Level 10 Meeting — the structured 90-minute weekly leadership meeting that is the heartbeat of EOS
argument-hint: "<prep | run | recap>"
---

# L10 Meeting

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Facilitate a Level 10 (L10) meeting — prepare the agenda, run each segment, and capture outcomes. This is the weekly meeting that drives accountability and problem-solving in EOS.

## Usage

```
/l10-meeting prep     — Prepare the L10 agenda (pull data, create Doc)
/l10-meeting run      — Walk through the L10 segment by segment
/l10-meeting recap    — Generate and share the meeting summary
```

If no argument is given, ask the user what phase they need.

## Workflow

### Phase 1: Prep (before the meeting)

Pull data from ~~project tracker to build the agenda. See the **l10-facilitation** skill for detailed preparation steps.

#### 1. Pull the Scorecard
- Fetch all tasks from the `Weekly Scorecard` List in ClickUp
- Identify which measurables have been updated this week
- Flag any missing updates — notify owners via ~~chat if connected
- Calculate: X of Y measurables on track

#### 2. Pull Rock Status
- Fetch all tasks from the current quarter's Rocks List
- Show current status for each Rock (On Track / Off Track)
- Note any status changes since last week

#### 3. Pull Last Week's To-Dos
- Fetch all tasks from the `Weekly To-Dos` List created in the last L10
- Check completion: Done vs Not Done
- Calculate completion rate (target: 90%+)

#### 4. Pull the Issues List
- Fetch tasks from `Short-Term Issues (L10)` List
- Sort by priority
- Note any new issues since last meeting

#### 5. Create the Meeting Doc
- Create a new Doc in the `L10 Meetings` folder
- Name: `L10 — [YYYY-MM-DD]`
- Pre-populate with the pulled data in the standard agenda template

Present the prepared agenda to the user:

```
L10 Meeting Prep — [Date]

📊 Scorecard: X/Y on track (Z% — target: 80%+)
🪨 Rocks: X/Y on track
✅ To-Dos: X/Y done (Z% — target: 90%+)
⚠️  Issues: X open (Y new this week)

Meeting Doc created: [link]
Ready to run?
```

### Phase 2: Run (during the meeting)

Walk through each segment of the L10 in order. See the **l10-facilitation** skill for detailed facilitation scripts and tips.

#### Segment 1: Segue (5 min)
- Prompt: "Let's start with the Segue — everyone share one piece of good news, personal or professional."
- Capture notes in the Doc
- After all have shared, move on: "Great — let's look at the Scorecard."

#### Segment 2: Scorecard Review (5 min)
- Display the Scorecard table from prep
- For each off-track measurable, ask: "Drop to Issues for IDS?"
- Update the Doc with any notes
- Move on: "Now let's review Rocks."

#### Segment 3: Rock Review (5 min)
- Display Rock status table
- For each Rock, ask the owner: "On track or off track?"
- Off-track Rocks: "Drop to Issues?"
- Update statuses in ClickUp
- Move on: "Customer and employee headlines."

#### Segment 4: Customer/Employee Headlines (5 min)
- Prompt: "Any notable customer wins, losses, or feedback? Any employee news?"
- Capture headlines in the Doc
- Any items that should be Issues → add to the list

#### Segment 5: To-Do Review (5 min)
- Display last week's To-Dos
- For each: "Done or not done?"
- Update statuses in ClickUp
- Calculate and report completion rate
- Not Done items: re-commit or drop to Issues
- Move on: "Now the main event — let's IDS."

#### Segment 6: IDS (60 min)
- Display the full Issues list (existing + newly dropped)
- Ask: "Which 3 issues are most important to solve today?"
- Number them #1, #2, #3

For each Issue, facilitate the IDS process:

**Identify:**
- "Who raised this? State the issue."
- "Is that the real issue, or is there something deeper?"
- Push to root cause

**Discuss:**
- "Open floor — what does everyone think?"
- Keep discussion focused, cut tangents
- "Any new input, or are we ready to solve?"

**Solve:**
- "What's the solve?"
- Create To-Dos with owners and 7-day deadlines
- "Does everyone agree? Moving on."

Update Issue status to "Solved" in ClickUp. Create To-Do tasks.

If time runs out: "We're at time for IDS. Remaining issues carry to next week. Let's conclude."

#### Segment 7: Conclude (5 min)
- Recap all new To-Dos created: "Here are this week's To-Dos: [list with owners]"
- Ask: "Any cascading messages for your teams?"
- Rate the meeting: "Everyone rate today's meeting, 1 to 10."
- Calculate and report average (target: 8+)
- If below 8: "What would make it better next time?"

### Phase 3: Recap (after the meeting)

#### 1. Finalize the Meeting Doc
- Update the Doc with all notes, decisions, and outcomes
- Record meeting rating and cascading messages

#### 2. Create To-Do Tasks
- For each new To-Do from IDS, create a task in the `Weekly To-Dos` List:
  - Assignee: the owner
  - Due date: 7 days from today
  - Source: "L10 Meeting"
  - Link to the Issue that spawned it (if applicable)

#### 3. Update Issue Statuses
- Mark solved Issues as "Solved" in ClickUp
- Update priorities on remaining Issues

#### 4. Share the Summary
Post a recap to ~~chat:

```
L10 Recap — [Date]

📊 Scorecard: X/Y on track (Z%)
🪨 Rocks: X/Y on track
✅ Last week's To-Dos: X/Y done (Z%)

Issues Solved:
- [Issue 1]: [solve summary]
- [Issue 2]: [solve summary]

New To-Dos:
- [To-Do 1] — @owner (due [date])
- [To-Do 2] — @owner (due [date])

Cascading Messages:
- [message]

Meeting Rating: X/10
```

## Notes

- The L10 agenda order is non-negotiable — it surfaces the Issues that make IDS productive.
- If the user wants to skip segments, gently explain why each matters, but respect their decision.
- L10 meetings should be same day, same time, every week. Consistency is key.
- See the **l10-facilitation** skill for detailed scripts, time management, and troubleshooting.
