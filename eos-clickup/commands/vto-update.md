---
description: Build or update the Vision/Traction Organizer (V/TO) — the 8-question document that aligns the entire leadership team on vision and plan
argument-hint: "<section name or 'full'>"
---

# V/TO Update

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Build or update the Vision/Traction Organizer (V/TO) — the single most important document in EOS. It answers 8 questions that align the entire leadership team on where the company is going and how it will get there.

## Usage

```
/vto-update full                — Build or review the complete V/TO
/vto-update core-values         — Work on Core Values
/vto-update core-focus          — Work on Core Focus
/vto-update 10-year-target      — Work on the 10-Year Target
/vto-update marketing-strategy  — Work on Marketing Strategy
/vto-update 3-year-picture      — Work on the 3-Year Picture
/vto-update 1-year-plan         — Work on the 1-Year Plan
/vto-update rocks               — Update the Rocks section (links to /quarterly-rocks)
/vto-update issues              — Review the long-term Issues list
```

If no argument is given, ask which section the user wants to work on — or offer to review the full V/TO.

## Workflow

### 1. Check for Existing V/TO

Search ~~project tracker for an existing V/TO Doc in the `Vision` Folder of the EOS Space.

- If found: pull the current content and present it for review
- If not found: guide the user through building one from scratch

### 2. Work Through Each Section

See the **eos-methodology** skill for the full V/TO framework.

#### Section 1: Core Values (3-7 values)

Coach the user through discovering their Core Values:

**If starting fresh:**
- "Think of 3-5 people in your company who exemplify the culture you want. What traits do they share?"
- "What behaviors do you reward? What would you fire someone for even if they're a top performer?"
- "If you could only keep 3 values, which would they be?"

**Validation criteria:**
- 3-7 values (fewer is better — more than 7 is too many to remember)
- Each value should be genuinely lived, not aspirational
- They should differentiate your culture (avoid generic values like "integrity")
- The team should be willing to hire and fire based on these values

**Format:**
```
Core Values:
1. [Value] — [One-sentence description of what this means in practice]
2. [Value] — [Description]
3. [Value] — [Description]
```

#### Section 2: Core Focus

Two parts:
- **Purpose / Cause / Passion**: Why does this company exist? (beyond making money)
- **Niche**: What does the company do better than anyone else?

**Coaching questions:**
- "Why did you start this company? What gets you out of bed?"
- "If money didn't matter, would you still do this work? Why?"
- "What specific thing does your company do better than any competitor?"
- "What would you NEVER do, even if it was profitable?"

**Format:**
```
Core Focus:
- Purpose: [Why we exist]
- Niche: [What we do better than anyone]
```

#### Section 3: 10-Year Target (BHAG)

One big, audacious long-term goal:

**Coaching questions:**
- "Where do you see this company in 10 years?"
- "What's the one goal that, if achieved, would mean everything else worked?"
- "Is this specific enough that everyone knows when you've hit it?"
- "Is this big enough to be scary but believable?"

**Good examples:**
- "Become the #1 EOS software platform with 50,000 companies"
- "$100M ARR"
- "Every mid-market company in North America uses our platform"

**Bad examples (too vague):**
- "Be successful"
- "Grow a lot"
- "Be the best"

#### Section 4: Marketing Strategy

Four components:

**Target Market:** Who is your ideal customer?
- Demographics (size, industry, geography)
- Psychographics (values, behaviors, pain points)
- "If you could only sell to one type of customer, who would it be?"

**3 Uniques:** What 3 things make you different from competitors?
- "What would your best customers say you do differently?"
- "If a competitor copied one of these, which two would still set you apart?"
- These should be provable, not just claims

**Proven Process:** Your proprietary way of delivering value
- "What's your step-by-step process for delivering results to customers?"
- Give it a name (e.g., "The EOS Process", "The 5-Step Growth Method")
- Document 3-7 high-level steps

**Guarantee:** What do you guarantee to customers?
- Can be explicit ("100% money-back guarantee") or implied ("We deliver on time, every time")
- "What promise would you be comfortable making public?"

#### Section 5: 3-Year Picture

Paint a vivid picture of the company 3 years from now:

**Quantitative:**
- Revenue target
- Profit target
- Number of employees
- Number of customers
- Key measurables

**Qualitative:**
- "What does the company look like? Where are the offices?"
- "What does the team look like?"
- "What are customers saying about you?"
- "What capabilities do you have that you don't have today?"

#### Section 6: 1-Year Plan

Specific, measurable targets for this year:

**Metrics:**
- Revenue target
- Profit target
- Key measurables (3-5 numbers)

**Goals (3-7 for the year):**
- "What are the most important things to accomplish this year?"
- Each goal should support the 3-Year Picture
- These become the basis for quarterly Rocks

#### Section 7: Quarterly Rocks

This section links to the current quarter's Rocks. See `/quarterly-rocks` for the full workflow.

- Pull and display current quarter Rocks from ~~project tracker
- Link to the Rocks Lists in ClickUp

#### Section 8: Issues List (Long-Term)

The parking lot for issues that are important but not urgent:

- Pull from the `Long-Term Issues (Parking Lot)` List
- Review quarterly: "Any of these ready to become Rocks or short-term Issues?"
- Ask: "Any new long-term issues to add?"

### 3. Save to ClickUp

After working through the sections:

- If creating a new V/TO: create a Doc in the `Vision` Folder with all 8 sections
- If updating: edit the existing Doc with the changes
- Use ClickUp Doc pages/nested structure for each section

Present the completed V/TO:
```
Vision/Traction Organizer — Updated ✓

Core Values: [X] values defined
Core Focus: Purpose and Niche defined
10-Year Target: [target]
Marketing Strategy: Target market, 3 uniques, proven process, guarantee
3-Year Picture: [revenue target], [key qualitative goals]
1-Year Plan: [revenue target], [X] annual goals
Quarterly Rocks: [X] Rocks set (linked)
Issues List: [X] long-term issues tracked

V/TO Doc saved in [location].
Share with your leadership team for alignment.
```

### 4. V/TO Review (Annual Cadence)

The V/TO should be reviewed:
- **Quarterly**: Sections 7-8 (Rocks and Issues) — updated every quarter
- **Annually**: Sections 5-6 (3-Year Picture and 1-Year Plan) — refreshed at the annual planning meeting
- **Rarely**: Sections 1-4 (Core Values, Core Focus, 10-Year Target, Marketing Strategy) — these are foundational and should change infrequently

When reviewing:
- "Has anything changed about your core values or focus?"
- "Are you still on track for the 3-Year Picture? Does it need adjusting?"
- "What are next year's targets and goals?"

## Notes

- The V/TO is a living document — it should be referenced weekly (in L10s) and updated quarterly.
- Sections 1-4 (Vision side) define WHERE you're going. Sections 5-8 (Traction side) define HOW you'll get there.
- The V/TO should fit on two pages. If it's longer, it's too detailed.
- Leadership team alignment on the V/TO is critical. If there's disagreement, IDS it.
- See the **eos-methodology** skill for how the V/TO connects to every other EOS tool.
