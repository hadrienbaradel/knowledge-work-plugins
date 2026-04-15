---
description: Scaffold the full EOS workspace in ClickUp — Spaces, Folders, Lists, Custom Fields, Docs, and Dashboards
argument-hint: "<company name>"
---

# Setup EOS

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Set up a complete EOS (Entrepreneurial Operating System) workspace inside ClickUp. This creates the full infrastructure for running Rocks, Scorecards, L10 Meetings, Issues, To-Dos, V/TO, and the Accountability Chart.

## Workflow

### 1. Gather Company Context

Ask the user:
- **Company name**: Used for naming the workspace and documents
- **Leadership team members**: Names and roles (needed for Accountability Chart and Scorecard owners)
- **Departments/teams**: Which teams will run EOS? (Sales, Engineering, Marketing, Operations, etc.)
- **Current quarter**: Which quarter are we setting up for? (e.g., Q2 2026)
- **Existing EOS maturity**: Are they new to EOS or migrating from another tool (Ninety.io, spreadsheets)?

If migrating from another tool, ask what data they want to bring over (Rocks, Scorecard history, V/TO content).

### 2. Create the EOS Space

Create a ClickUp Space named `EOS` (or `EOS — [Company Name]` if the user prefers). This is the top-level container for all EOS content.

See the **clickup-eos-architecture** skill for the complete workspace structure.

### 3. Create Folders and Lists

Create the following Folders inside the EOS Space:

**Folder: Vision**
- Doc: Vision/Traction Organizer (V/TO) — use the V/TO template from the **eos-methodology** skill

**Folder: Rocks**
- List: `[Quarter] [Year] Rocks (Company)` — e.g., "Q2 2026 Rocks (Company)"
- List: `[Quarter] [Year] Rocks ([Department])` — one per department the user specified
- Add custom fields to each List:
  - Rock Owner (People field)
  - Status: `Not Started`, `On Track`, `Off Track`, `Done`, `Not Done`
  - Quarter (Dropdown)
  - Level: `Company`, `Department`, `Individual`
  - Department (Dropdown with user's departments)
  - SMART Check (Checkbox)

**Folder: Scorecard**
- List: `Weekly Scorecard`
- Add custom fields:
  - Owner (People field)
  - Goal (Number field)
  - Actual (Number field)
  - Category (Dropdown: Revenue, Customer, Operations, People, Marketing, Engineering)

**Folder: Issues**
- List: `Short-Term Issues (L10)`
- List: `Long-Term Issues (Parking Lot)`
- Add custom fields to both:
  - Raised By (People field)
  - Priority: 1 (Urgent), 2 (Important), 3 (Backlog)
  - IDS Status: `Identified`, `Discussing`, `Solved`, `Archived`
  - Source (Dropdown: Scorecard, Rock Review, Customer, Employee, Other)

**Folder: L10 Meetings**
- Doc: `L10 Meeting Template` — with the standard L10 agenda structure
- This folder will hold weekly meeting Docs

**Folder: To-Dos**
- List: `Weekly To-Dos`
- Add custom fields:
  - Owner (People field)
  - Source (Dropdown: L10 Meeting, IDS, Rock Milestone, Ad Hoc)
  - Status: `Open`, `Done`, `Not Done`

**Folder: People**
- Doc: `Accountability Chart` — with the standard structure (Visionary, Integrator, department heads)
- Populate with leadership team members the user provided

**Folder: Processes**
- Doc: `Core Processes — Index` — placeholder for the user to document their core processes later

### 4. Create the EOS Command Center Dashboard

Create a ClickUp Dashboard named `EOS Command Center` with the following widgets:

| Widget | Type | Source | Shows |
|--------|------|--------|-------|
| Scorecard Summary | Table | Weekly Scorecard List | All measurables with on/off track status |
| Rock Progress | Status chart | Current quarter Rocks | % on track vs off track |
| To-Do Completion | Pie chart | Weekly To-Dos | Done vs Not Done |
| Issues by Priority | Bar chart | Short-Term Issues | Count by priority level |
| Quarterly Timeline | Calendar/Timeline | Rocks | Rock due dates and milestones |

### 5. Set Up Automations (Optional)

Suggest these ClickUp automations to the user:

| Automation | Trigger | Action | Purpose |
|-----------|---------|--------|---------|
| Rock → Issue | Rock status changes to "Off Track" | Create task in Short-Term Issues | Auto-surfaces off-track Rocks for L10 |
| To-Do overdue | To-Do due date passes and status is not "Done" | Change status to "Not Done" | Enforces 7-day accountability |
| Scorecard reminder | Every Monday at 9am | Send notification to Scorecard owners | Ensures data is updated before L10 |

Note: Automations may require manual setup by the user in the ClickUp UI depending on their plan.

### 6. Present Summary and Next Steps

After creating the workspace, present a summary:

```
EOS Workspace Setup Complete ✓

Created:
- EOS Space with 7 Folders
- [X] Lists with custom fields
- [X] Docs (V/TO, Accountability Chart, L10 Template)
- EOS Command Center Dashboard

Next steps:
1. /vto-update — Fill in your Vision/Traction Organizer
2. /quarterly-rocks — Set your first quarter's Rocks
3. Build your Scorecard — Add 5-15 weekly measurables
4. Schedule your first L10 — Same day, same time, every week
5. /l10-meeting — Run your first Level 10 Meeting
```

Ask if the user wants to proceed with any of these next steps immediately.

## Notes

- This command creates the full workspace structure. Individual components can be modified later.
- If the user already has an EOS Space, ask whether to extend it or start fresh.
- Custom field availability depends on the user's ClickUp plan. If custom fields are not available, use task descriptions and labels as fallbacks.
- The workspace structure follows the architecture defined in the **clickup-eos-architecture** skill.
