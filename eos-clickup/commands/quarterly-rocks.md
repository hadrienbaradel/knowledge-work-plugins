---
description: Plan and set quarterly Rocks — the 3-7 most important 90-day priorities for the company and each team member
argument-hint: "<set | review | close>"
---

# Quarterly Rocks

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Manage the quarterly Rock cycle — set new Rocks, track progress, and close out the quarter. Rocks are the 3-7 most important things for the next 90 days.

## Usage

```
/quarterly-rocks set      — Set Rocks for a new quarter
/quarterly-rocks review   — Review current quarter Rock status
/quarterly-rocks close    — Close out the quarter and prepare for the next one
```

If no argument is given, ask what phase of the quarterly cycle the user is in.

## Workflow

### Set: New Quarter Rock Setting

See the **rocks-management** skill for the complete Rock setting methodology.

#### 1. Review Context

Pull context from ~~project tracker:
- Last quarter's Rock completion rate and outcomes
- The V/TO's 1-Year Plan goals (from the V/TO Doc)
- The Scorecard (any metrics consistently off-track that need a Rock)
- The Long-Term Issues list (anything ready to be tackled)

Present a summary:
```
Context for [Quarter] Rock Setting:

Last quarter: X/Y Rocks completed (Z%)
Carried over: [list of incomplete Rocks still relevant]
1-Year Plan goals: [key goals from V/TO]
Scorecard flags: [metrics off-track 3+ weeks]
Long-term Issues ready: [issues to consider]
```

#### 2. Brainstorm Rock Candidates

Guide the team through brainstorming:
- "What are the 3-7 most important things for the company this quarter?"
- "Looking at the 1-Year Plan, what moves us closest to those goals?"
- "What, if not addressed this quarter, will hold us back?"
- "Any carried-over Rocks from last quarter to recommit to?"

Capture all candidates. Don't filter yet.

#### 3. SMART Validation

For each candidate Rock, validate against SMART criteria. See the **rocks-management** skill for the full SMART checklist and rewrite examples.

For each Rock, challenge:
- **Specific**: "What exactly will be delivered?"
- **Measurable**: "How will we know it's done?"
- **Attainable**: "Can this be done in 90 days?"
- **Realistic**: "Does the owner have capacity?"
- **Timely**: "What are the milestones along the way?"

Help rewrite vague Rocks into SMART ones:
- Before: "Improve customer retention"
- After: "Reduce monthly churn from 4.2% to 2.5% by implementing automated onboarding sequence by [end of quarter]"

#### 4. Prioritize and Select

Help the team narrow to 3-7 company Rocks:
- "You have [X] candidates. Which 3-7 will have the biggest impact on your 1-Year Plan?"
- "If you could only do 3, which would they be?"
- Remaining candidates go to the Issues List or next quarter's consideration

Then for each department/team:
- Each person should own 3-7 Rocks total (company + individual)
- "Does [Name] have too many? Which are truly the top priorities?"

#### 5. Assign Ownership and Milestones

For each selected Rock:
- Assign ONE owner (no co-ownership)
- Set 2-4 milestones at roughly weeks 3, 6, 9, 12
- Define "done" criteria explicitly

#### 6. Create in ClickUp

For each Rock, create a task in the appropriate Rocks List:

- **Company Rocks** → `[Quarter] [Year] Rocks (Company)` List
- **Department Rocks** → `[Quarter] [Year] Rocks ([Department])` List

Task fields:
- Title: Clear, SMART Rock description
- Assignee: Rock owner
- Due date: Last day of the quarter
- Status: `On Track`
- Custom fields: Quarter, Level, Department, SMART Check ✅
- Description: Done criteria + milestones as checklist

Also create corresponding ClickUp Goals if the user wants goal tracking.

Present the final Rocks:
```
[Quarter] [Year] Rocks — Set ✓

Company Rocks (X):
1. [Rock] — Owner: [Name]
2. [Rock] — Owner: [Name]
...

[Department] Rocks:
- [Name]: [Rock 1], [Rock 2], [Rock 3]
...

All Rocks created in ClickUp with milestones.
First milestone check: Week 3 ([date])
```

### Review: Mid-Quarter Rock Status

#### 1. Pull Current Status
Fetch all Rocks from current quarter Lists in ClickUp. Present a status table:

```
Rock Review — [Date] (Week X of 13)

| Rock | Owner | Status | Milestone Progress |
|------|-------|--------|--------------------|
| [Rock 1] | [Name] | ✅ On Track | 2/4 milestones hit |
| [Rock 2] | [Name] | ❌ Off Track | 0/3 milestones hit |
...

Summary: X/Y on track (Z%)
Quarter progress: Week X of 13 (X%)
```

#### 2. Flag Concerns
- Rocks that are Off Track with no recent updates
- Rocks where milestone dates have passed without completion
- Owners with all Rocks off-track (capacity issue?)

#### 3. Suggest Actions
- Off-track Rocks → "Should we IDS this in the next L10?"
- Stale Rocks → "Has this Rock been deprioritized? Should we formally update it?"
- Ahead-of-schedule Rocks → "Any stretch goals to add?"

### Close: End-of-Quarter Review

#### 1. Score Each Rock
Pull all Rocks and ask for final status:
- **Done**: Rock is complete and meets success criteria → mark as Done in ClickUp
- **Not Done**: Rock is incomplete → mark as Not Done in ClickUp

No partial credit — each Rock is binary.

#### 2. Calculate Completion Rate
```
Q[X] [Year] Rock Review

Company Rocks: X/Y done (Z%)
[Department 1]: X/Y done (Z%)
[Department 2]: X/Y done (Z%)
...
Overall: X/Y done (Z%)

Target: 80%+
```

#### 3. Review Each Rock

For Not Done Rocks:
- "What prevented completion?"
- "Does this carry over to next quarter, or is it no longer relevant?"
- "What would we do differently?"

For Done Rocks:
- "Did this deliver the impact we expected?"
- "What did we learn?"

#### 4. Archive and Prepare
- Rename current quarter Lists: append `— ARCHIVED`
- Create new Lists for next quarter
- Carry over relevant Not Done Rocks (don't auto-carry — evaluate each)
- Ask: "Ready to set next quarter's Rocks? Use `/quarterly-rocks set`"

## Notes

- Rocks are 90-day priorities — if it takes less than a week, it's a To-Do, not a Rock.
- Each person should own 3-7 Rocks maximum. More than that dilutes focus.
- The SMART check is non-negotiable. Vague Rocks produce vague results.
- See the **rocks-management** skill for detailed anti-patterns, rewrite examples, and tracking guidance.
