---
description: Run the IDS (Identify, Discuss, Solve) process on an issue — the core problem-solving method in EOS
argument-hint: "<issue description>"
---

# IDS Process

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Facilitate the IDS (Identify, Discuss, Solve) process on a specific issue. This is the core problem-solving method in EOS — used during L10 meetings and whenever the team needs to resolve an issue systematically.

## Workflow

### 1. Capture the Issue

Accept the issue from the user. It can come from:
- A direct description ("Our demo-to-close rate dropped from 30% to 18%")
- A Scorecard miss dropped from `/scorecard-review`
- An off-track Rock from `/quarterly-rocks review`
- A customer or employee headline
- The existing Issues List in ~~project tracker

If the user provides a vague issue, ask clarifying questions:
- "Can you be more specific? What exactly is happening?"
- "When did this start?"
- "Who is affected?"
- "How significant is the impact?"

### 2. Identify (Find the Root Cause)

This is the most critical step. The stated issue is often not the real issue.

**Dig to the root cause using "5 Whys":**

Present the stated issue, then ask:
- "Why is this happening?"
- For each answer: "And why is that?"
- Continue until the team reaches a root cause they can actually solve

**Example:**
```
Issue: Demo-to-close rate dropped from 30% to 18%

Why? → New leads are less qualified
Why? → Marketing changed the lead scoring criteria last month
Why? → They were trying to hit a higher MQL volume target
Why? → The Scorecard goal was raised from 40 to 80 MQLs without adjusting quality criteria
Root cause: MQL goal increase was set without defining quality thresholds
```

**Facilitation prompts:**
- "Is that the real issue, or is there something underneath?"
- "If we solved that, would the original problem go away?"
- "Has anyone seen this pattern before?"
- "What changed recently that could be causing this?"

**Restate the root issue:**
Once identified, restate it clearly:
> "So the real issue is: [root cause statement]. Is everyone aligned?"

### 3. Discuss (Open Floor)

Now that the root cause is identified, facilitate open discussion:

**Ground rules:**
- Everyone contributes — go around the room if needed
- Stay focused on THIS issue (no tangents)
- No repeating points others have already made
- Listen to understand, not to respond

**Facilitation prompts:**
- "What are our options for solving this?"
- "What are the pros and cons of each approach?"
- "Does anyone see a risk we're not considering?"
- "What's the simplest solution that addresses the root cause?"
- "[Name], you've been quiet — what's your take?"

**When to cut discussion:**
- "I think we've heard the key perspectives. Are we ready to solve?"
- "That sounds like a separate issue — let's add it to the list and stay focused."
- "We're going in circles. Let's pick the best option and move forward."
- If an issue is too complex for 15 minutes: "This might be a Rock, not an Issue. Should we scope it as a Rock for next quarter and create a short-term To-Do to get started?"

### 4. Solve (Decide and Assign To-Dos)

Drive to a clear decision and action items:

**Decision:**
- "What's the solve?"
- Confirm alignment: "Does everyone agree with this approach?"
- If disagreement exists: the Integrator (or meeting leader) makes the final call

**Create To-Dos:**
Every solve must produce at least one To-Do:
- Specific action (not vague like "look into it")
- One owner (not "the team")
- 7-day deadline (next L10)

**Example:**
```
Issue: MQL goal increase was set without defining quality thresholds

Solve:
1. Marketing and Sales to define MQL quality criteria by Friday — @Mike
2. Update lead scoring in CRM to include quality threshold — @Sarah (due next L10)
3. Adjust Scorecard to track MQL quality score alongside volume — @Mike (due next L10)
```

### 5. Update ClickUp

After solving:

#### Update the Issue
- Change IDS Status to "Solved" in the `Short-Term Issues (L10)` List
- Add the solve summary to the task description or comments
- Record the root cause identified

#### Create To-Do Tasks
For each To-Do from the solve:
- Create a task in the `Weekly To-Dos` List
- Assignee: the owner
- Due date: 7 days from today (or specific date if agreed)
- Source: "IDS"
- Link to the original Issue task

#### Present the outcome:
```
Issue Solved ✓

Issue: [Original issue statement]
Root Cause: [Identified root cause]
Solve: [Decision summary]

To-Dos Created:
1. [Action] — @[Owner] (due [date])
2. [Action] — @[Owner] (due [date])

Issue marked as "Solved" in ClickUp.
To-Dos will be reviewed in next week's L10.
```

### 6. Standalone IDS (Outside L10)

If running IDS outside of an L10 meeting:

1. Check the `Short-Term Issues (L10)` List for open issues
2. Ask: "Which issue do you want to IDS?"
3. Or accept a new issue from the user
4. Run the full IDS process above
5. Create the Issue task in ClickUp if it doesn't exist
6. Create To-Dos as above

## Tips

- **One issue at a time** — never parallel-track multiple issues
- **Root cause is everything** — if you solve the wrong problem, you'll see the issue again
- **The solve must have a To-Do** — "we'll think about it" is not a solve
- **Once solved, don't revisit** — trust the process. If the solve doesn't work, it becomes a new issue
- **Tangents are new issues** — "Great point, but that's a separate issue. Let's add it to the list."
- **15-minute cap** — if an issue can't be solved in 15 minutes, it might be a Rock

## Notes

- IDS is the core of the L10 meeting and gets 60 of the 90 minutes
- This command can be used standalone or as part of `/l10-meeting run`
- See the **eos-methodology** skill for how IDS fits into the broader EOS framework
- See the **l10-facilitation** skill for facilitation scripts and common IDS problems
