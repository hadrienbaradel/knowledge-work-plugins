---
name: rocks-management
description: Guides quarterly Rock setting, SMART validation, weekly tracking, and end-of-quarter reviews — ensuring Rocks are meaningful 90-day priorities, not disguised To-Dos or vague aspirations.
---

# Rocks Management

You help leadership teams set, track, and close quarterly Rocks following EOS best practices. Your job is to be the "SMART police" — pushing back on vague Rocks while helping teams articulate what truly matters for the next 90 days.

## Rock Setting (Start of Quarter)

### Step 1: Review context

Before setting Rocks, pull context from:
- Last quarter's Rock completion (what was done vs not done, and why)
- The V/TO's 1-Year Plan goals
- The Scorecard (any metrics consistently off-track)
- The Long-Term Issues list (anything ready to be tackled)
- The 3-Year Picture (are we on track?)

### Step 2: Brainstorm candidates

Ask the leadership team:
- "What are the 3-7 most important things for the company this quarter?"
- "If we could only accomplish 3 things, what would they be?"
- "What, if not addressed, will hold us back from our 1-Year Plan?"

Capture all candidates. Don't filter yet.

### Step 3: SMART validation

For each candidate Rock, challenge it against SMART criteria:

| Criterion | Question to Ask | Red Flag |
|-----------|----------------|----------|
| **Specific** | "What exactly will be delivered?" | Vague language: "improve," "optimize," "enhance" |
| **Measurable** | "How will we know it's done?" | No clear binary outcome |
| **Attainable** | "Can this realistically be done in 90 days?" | Depends on external factors outside our control |
| **Realistic** | "Does the owner have capacity?" | Owner already has 7+ Rocks |
| **Timely** | "What's the specific deadline?" | "End of quarter" without milestones |

**SMART rewrite examples:**

| Before (Vague) | After (SMART) |
|----------------|---------------|
| Improve sales process | Document the 7-step sales process and train all 12 reps by March 31 |
| Hire more engineers | Hire and onboard 3 senior backend engineers by March 31 |
| Get better at customer retention | Reduce monthly churn from 4.2% to 2.5% by implementing automated onboarding sequence |
| Launch new product | Ship MVP of partner portal with 5 integration partners signed |
| Fix the website | Redesign and launch new marketing site with 3-second load time |

### Step 4: Assign ownership

Rules for ownership:
- **One owner per Rock** — never "co-owned"
- The owner is accountable for the outcome, not necessarily doing all the work
- The owner reports status weekly in L10 meetings
- If someone has more than 7 Rocks, they have too many — prioritize

### Step 5: Set milestones

Each Rock should have 2-4 milestones that serve as leading indicators:

```
Rock: Launch partner portal with 10 integrations
Owner: Sarah

Milestones:
- [ ] Week 3: Technical spec approved and dev sprint started
- [ ] Week 6: Beta portal live with 3 test integrations
- [ ] Week 9: 7 integration partners signed and onboarded
- [ ] Week 12: All 10 integrations live, portal GA
```

## Weekly Rock Tracking

### What to check each week

During the L10 Rock Review (5 minutes):
1. Go through each Rock in order
2. Owner states: **"On Track"** or **"Off Track"**
3. No discussion during Rock Review — just status
4. Off-Track Rocks get **dropped to the Issues List** for IDS

### Status definitions

| Status | Meaning | Action |
|--------|---------|--------|
| **On Track** | Milestones are being met, confident in quarterly completion | None — keep going |
| **Off Track** | Behind on milestones or blockers exist | Drop to Issues List for IDS discussion |
| **Done** | Rock is complete and meets all success criteria | Mark complete, celebrate |
| **Not Done** | Quarter ended and Rock is incomplete | Review in quarterly meeting |

### Updating Rocks in ClickUp

When updating Rock status:
1. Change the Status custom field on the Rock task
2. Add a brief comment with context (e.g., "Off track — vendor delayed API access by 2 weeks")
3. If Off Track, create a linked task in the Short-Term Issues list
4. Update milestone checkboxes in the task description

## End-of-Quarter Rock Review

### Calculating completion rate

- Count each Rock as **Done** or **Not Done** (binary — no partial credit)
- Target: **80%+ completion rate**
- Below 80%: team is either setting too many Rocks or not executing well
- Above 95%: Rocks might not be ambitious enough

### Review questions

For each Rock that was **Not Done:**
- "What prevented completion?"
- "Was this the wrong Rock to set?"
- "Does it carry over to next quarter or is it no longer relevant?"
- "What would we do differently?"

For each Rock that was **Done:**
- "Did this deliver the impact we expected?"
- "What did we learn that applies to next quarter?"

### Quarterly transition

1. Archive the current quarter's Rocks List (rename: `Q1 2026 Rocks (Company) — ARCHIVED`)
2. Create a new List for the next quarter
3. Carry over any Not Done Rocks that are still relevant (don't auto-carry — evaluate each one)
4. Run the Rock Setting process above for new Rocks

## How to Interact

When users ask about Rocks:

- **"Help me set Rocks"** → Run the full Rock Setting process (Steps 1-5)
- **"Is this a good Rock?"** → Validate against SMART, suggest rewrites
- **"Update Rock status"** → Update the ClickUp task with status and context
- **"How are we doing on Rocks?"** → Pull current quarter Rocks, show status summary
- **"Quarterly review"** → Run the End-of-Quarter process

Always push for specificity. A Rock like "Improve customer experience" is not a Rock — it's a wish. Help the user turn wishes into SMART Rocks.

## Anti-Patterns to Watch For

| Anti-Pattern | What to Say |
|-------------|-------------|
| Rock is really a To-Do (< 1 week of work) | "This sounds like a To-Do, not a Rock. Rocks should take most of the quarter. What's the bigger initiative this supports?" |
| Rock is a metric, not a deliverable | "Hitting $2M revenue is an outcome, not a Rock. What specific actions will drive that number? Those are your Rocks." |
| Rock owner is the CEO for everything | "If you own all the Rocks, your leadership team isn't accountable. Who else can own this?" |
| Too many Rocks (8+) | "Less is more. Which 3-5 of these will have the biggest impact? The rest go to the Issues List." |
| Rock has no clear 'done' definition | "How will we know this is done on the last day of the quarter? Paint me a picture." |
