---
name: clickup-eos-architecture
description: Maps every EOS tool and process to ClickUp's native features — Spaces, Folders, Lists, Custom Fields, Goals, Dashboards, and Docs — so the entire operating system lives in one workspace.
---

# ClickUp EOS Architecture

This skill defines exactly how to structure a ClickUp workspace to run EOS. Every EOS component maps to native ClickUp features so that data flows naturally between tools (e.g., off-track Rocks automatically surface in L10 meeting agendas).

## Workspace Structure

```
ClickUp Workspace
├── Space: EOS
│   ├── Folder: Vision
│   │   └── Doc: Vision/Traction Organizer (V/TO)
│   │
│   ├── Folder: Rocks
│   │   ├── List: Q1 2026 Rocks (Company)
│   │   ├── List: Q1 2026 Rocks (Department — Sales)
│   │   ├── List: Q1 2026 Rocks (Department — Engineering)
│   │   └── ... (one List per department per quarter)
│   │
│   ├── Folder: Scorecard
│   │   └── List: Weekly Scorecard
│   │
│   ├── Folder: Issues
│   │   ├── List: Short-Term Issues (L10)
│   │   └── List: Long-Term Issues (Parking Lot)
│   │
│   ├── Folder: L10 Meetings
│   │   └── Doc: L10 Meeting Notes (recurring)
│   │
│   ├── Folder: To-Dos
│   │   └── List: Weekly To-Dos
│   │
│   ├── Folder: People
│   │   ├── Doc: Accountability Chart
│   │   └── List: People Analyzer
│   │
│   └── Folder: Processes
│       ├── Doc: Core Process — Sales
│       ├── Doc: Core Process — Onboarding
│       └── ... (one Doc per core process)
│
└── Dashboard: EOS Command Center
```

## Component Mapping

### Rocks → ClickUp Lists + Goals

**List structure (one List per team per quarter):**

| Custom Field | Type | Purpose |
|-------------|------|---------|
| Rock Owner | People | Single assignee — the one person accountable |
| Status | Status | `Not Started` → `On Track` → `Off Track` → `Done` → `Not Done` |
| Quarter | Dropdown | Q1, Q2, Q3, Q4 + Year |
| Level | Dropdown | Company, Department, Individual |
| Department | Dropdown | Sales, Engineering, Marketing, Operations, Finance, etc. |
| SMART Check | Checkbox | Confirmed as Specific, Measurable, Attainable, Realistic, Timely |

**ClickUp Goals integration:**
- Create a Goal Folder for each quarter (e.g., "Q1 2026 Rocks")
- Each Rock becomes a Goal Target linked to the task in the Rocks List
- Goal targets are binary: complete or not complete (matching EOS "done/not done")
- Roll up to a quarterly completion percentage on the Dashboard

**Task template for a Rock:**
```
Title: [Clear, SMART Rock description]
Assignee: [Rock Owner]
Due Date: [Last day of the quarter]
Status: On Track
Custom Fields:
  Quarter: Q1 2026
  Level: Company
  Department: —
  SMART Check: ✅
Description:
  ## Rock Definition
  [What does "done" look like? Be specific.]

  ## Key Milestones
  - [ ] Milestone 1 (by Week 4)
  - [ ] Milestone 2 (by Week 8)
  - [ ] Milestone 3 (by Week 12)

  ## Success Criteria
  [How will we objectively know this is complete?]
```

### Scorecard → ClickUp List + Dashboard

**List structure (Weekly Scorecard):**

| Custom Field | Type | Purpose |
|-------------|------|---------|
| Owner | People | Who is accountable for this measurable |
| Goal | Number | The target number for the week |
| Actual | Number | The actual number achieved |
| On Track | Formula/Label | Automatically flags if Actual < Goal |
| Category | Dropdown | Revenue, Customer, Operations, People, Marketing |
| Trailing 13 Weeks | — | Use subtasks or a linked view to track historical data |

**Weekly update workflow:**
1. Before each L10, owners update their "Actual" field
2. The Dashboard auto-calculates on-track vs off-track
3. Any missed measurable gets a comment or linked Issue for L10 discussion

**Dashboard widgets for Scorecard:**
- Table widget showing all measurables with RAG (red/amber/green) status
- Line chart widget showing trailing 13-week trends per measurable
- Status pie chart: % on-track vs off-track

### Issues → ClickUp List

**List structure (Short-Term Issues):**

| Custom Field | Type | Purpose |
|-------------|------|---------|
| Raised By | People | Who identified the issue |
| Priority | Priority | 1 (urgent) → 2 → 3 (backlog) — set during IDS |
| IDS Status | Status | `Identified` → `Discussing` → `Solved` → `Archived` |
| Source | Dropdown | Scorecard, Rock Review, Customer, Employee, Other |
| Related Rock | Relationship | Links to a Rock if relevant |
| Solve Notes | Text | What was decided during IDS |

**Long-Term Issues (parking lot):**
- Same structure but with a "Revisit Date" date field
- Reviewed quarterly during the quarterly meeting
- Issues move from Long-Term to Short-Term when ready to be solved

### To-Dos → ClickUp Tasks

**List structure (Weekly To-Dos):**

| Custom Field | Type | Purpose |
|-------------|------|---------|
| Owner | People | Single person accountable |
| Due Date | Date | Always 7 days from creation (next L10) |
| Source | Dropdown | L10 Meeting, IDS, Rock Milestone, Ad Hoc |
| Related Issue | Relationship | Links back to the Issue that spawned this To-Do |
| Status | Status | `Open` → `Done` → `Not Done` |

**Rules:**
- To-Dos are always 7-day commitments
- Status is binary at review time: Done or Not Done
- Not Done To-Dos get discussed — either re-committed or dropped to Issues

### L10 Meetings → ClickUp Docs

**Doc template (created weekly):**

```markdown
# L10 Meeting — [Date]

## Segue (5 min)
- [Team member]: [Good news — personal or professional]

## Scorecard Review (5 min)
[Auto-pulled from Scorecard List — shows off-track items]

| Measurable | Owner | Goal | Actual | Status |
|-----------|-------|------|--------|--------|

**Dropped to Issues:** [list any off-track items moved to Issues]

## Rock Review (5 min)
[Auto-pulled from current quarter Rocks List]

| Rock | Owner | Status |
|------|-------|--------|

**Dropped to Issues:** [list any off-track Rocks]

## Customer/Employee Headlines (5 min)
- [Headlines shared by team]

## To-Do Review (5 min)
[Auto-pulled from last week's To-Dos]

| To-Do | Owner | Status |
|-------|-------|--------|

**Completion rate:** X/Y (target: 90%+)

## IDS (60 min)
### Issue 1: [Title]
- **Identified:** [Root cause]
- **Discussed:** [Key points]
- **Solved:** [Decision + To-Dos created]

### Issue 2: [Title]
...

## Conclude (5 min)
- **New To-Dos:** [list with owners]
- **Cascading messages:** [what to communicate to teams]
- **Meeting rating:** [each person rates 1-10]
- **Average rating:** [X/10]
```

### V/TO → ClickUp Doc

**Single Doc with 8 sections** matching the V/TO framework. Use ClickUp Doc headers and nested pages:

```
Doc: Vision/Traction Organizer
├── Page: Core Values
├── Page: Core Focus
├── Page: 10-Year Target
├── Page: Marketing Strategy
├── Page: 3-Year Picture
├── Page: 1-Year Plan
├── Page: Quarterly Rocks (links to Rocks Folder)
└── Page: Issues List (links to Long-Term Issues List)
```

### Accountability Chart → ClickUp Doc or List

**As a Doc:** Visual diagram with nested headings per function:

```
# Accountability Chart

## Visionary
**Seat holder:** [Name]
1. R&D / New ideas
2. Creative problem-solving
3. Big relationships
4. Culture
5. Major business decisions

## Integrator
**Seat holder:** [Name]
1. L10 meeting management
2. P&L management
3. Special projects
4. Removes obstacles for departments
5. Integrates the leadership team

## Sales/Marketing
**Seat holder:** [Name]
1. [Role 1]
2. [Role 2]
...
```

**As a List:** One task per seat with custom fields for seat holder, GWC rating, and 5 roles.

### EOS Command Center Dashboard

The Dashboard provides a single-pane-of-glass view:

| Widget | Source | Shows |
|--------|--------|-------|
| Scorecard table | Weekly Scorecard List | All measurables with RAG status |
| Rock progress | Current quarter Rocks | % on-track vs off-track |
| To-Do completion | Weekly To-Dos | Last week's completion rate |
| Issues count | Short-Term Issues | Number of open issues by priority |
| Quarterly progress | Goals | Days remaining in quarter + Rock completion |
| Meeting history | L10 Docs | Last 4 meeting ratings |

## Naming Conventions

| Entity | Convention | Example |
|--------|-----------|---------|
| Spaces | Title case | `EOS` |
| Folders | Title case | `Rocks`, `Scorecard`, `L10 Meetings` |
| Lists | Quarter + team | `Q1 2026 Rocks (Company)` |
| Tasks (Rocks) | Verb + deliverable | `Launch partner portal with 10 integrations` |
| Tasks (To-Dos) | Verb + specific action | `Send pricing proposal to Acme Corp` |
| Tasks (Issues) | Problem statement | `Sales pipeline down 20% from Q4` |
| Docs | Descriptive title | `Vision/Traction Organizer`, `L10 — 2026-01-15` |
| Custom Fields | Title case | `Rock Owner`, `IDS Status`, `SMART Check` |

## Automation Opportunities

ClickUp automations that support EOS workflows:

| Trigger | Action | Purpose |
|---------|--------|---------|
| Rock status → Off Track | Create task in Short-Term Issues | Auto-surfaces problems for L10 |
| To-Do due date passed + not Done | Change status to Not Done | Enforces 7-day accountability |
| New quarter starts | Create new Rocks List from template | Streamlines quarterly pulsing |
| Scorecard Actual < Goal | Add comment tagging owner | Flags missed measurables |
| Issue status → Solved | Create To-Do tasks for solve actions | Ensures IDS produces action items |
