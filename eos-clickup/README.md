# EOS ClickUp Plugin

An AI-powered Entrepreneurial Operating System (EOS) implementation inside ClickUp. Designed for [Cowork](https://claude.com/product/cowork), Anthropic's agentic desktop application — though it also works in Claude Code. Replaces standalone EOS tools like Ninety.io by bringing the full EOS framework into your existing project management workspace, with AI facilitation for every process.

## Installation

```
claude plugins add knowledge-work-plugins/eos-clickup
```

## What It Does

This plugin gives you an AI-powered EOS facilitator that can:

- **Set up your EOS workspace** — Scaffold the complete EOS infrastructure in ClickUp: Spaces, Folders, Lists, Custom Fields, Dashboards, and Docs.
- **Run Level 10 Meetings** — Facilitate the full 90-minute L10 agenda: Segue, Scorecard, Rock Review, Headlines, To-Do Review, IDS, and Conclude.
- **Manage quarterly Rocks** — Set SMART Rocks, validate them, assign owners and milestones, track weekly status, and close out quarters.
- **Track your Scorecard** — Review weekly measurables, flag off-track metrics, analyze 13-week trends, and surface issues for IDS.
- **Solve issues with IDS** — Guide the team through Identify, Discuss, Solve — the core EOS problem-solving process.
- **Build your V/TO** — Coach you through the 8 questions of the Vision/Traction Organizer with structured prompts.

## Commands

| Command | What It Does |
|---|---|
| `/setup-eos` | Scaffold the full EOS workspace in ClickUp (Spaces, Lists, Custom Fields, Dashboards) |
| `/l10-meeting` | Run a Level 10 Meeting — prep the agenda, facilitate each segment, capture outcomes |
| `/quarterly-rocks` | Set, review, or close quarterly Rocks with SMART validation |
| `/scorecard-review` | Review weekly Scorecard, analyze trends, flag off-track metrics |
| `/ids-process` | Run the IDS (Identify, Discuss, Solve) process on any issue |
| `/vto-update` | Build or update the Vision/Traction Organizer |

## Skills

| Skill | What It Covers |
|---|---|
| `eos-methodology` | The Six Key Components, V/TO, Rocks, Scorecard, L10, IDS, Accountability Chart, quarterly cadence |
| `clickup-eos-architecture` | Complete ClickUp workspace structure — how every EOS tool maps to Spaces, Lists, Custom Fields, Dashboards |
| `rocks-management` | SMART Rock setting, weekly tracking, end-of-quarter reviews, anti-patterns |
| `scorecard-tracking` | Building measurables, weekly review process, 13-week trend analysis, leading vs lagging indicators |
| `l10-facilitation` | L10 agenda management, segment scripts, IDS facilitation, time discipline, meeting health indicators |

## Example Workflows

### Setting Up EOS for the First Time

```
You: /setup-eos
Claude: What's your company name, and who's on the leadership team?
You: Acme Corp. Leadership: Sarah (CEO), Mike (VP Sales), Lisa (VP Eng), James (VP CS)
Claude: What departments/teams will run EOS?
You: Sales, Engineering, Customer Success, Marketing
Claude: [Creates the full EOS workspace: Space, Folders, Lists, Custom Fields, Dashboard]
Claude: EOS workspace ready! Next step: /vto-update to fill in your Vision/Traction Organizer.
```

### Running a Weekly L10

```
You: /l10-meeting prep
Claude: [Pulls Scorecard, Rock status, To-Dos, and Issues from ClickUp]
Claude: Scorecard: 5/7 on track. Rocks: 4/5 on track. Last week's To-Dos: 8/9 done (89%).
        4 open Issues. Meeting Doc created. Ready to run?
You: Let's go
Claude: [Walks through each segment: Segue → Scorecard → Rocks → Headlines → To-Dos → IDS → Conclude]
Claude: [Creates To-Dos, updates Issues, posts recap to Slack]
```

### Setting Quarterly Rocks

```
You: /quarterly-rocks set
Claude: [Pulls last quarter results, V/TO goals, and Scorecard flags]
Claude: Last quarter: 5/7 Rocks done (71%). Two carried over. Here's the context...
        What are the 3-7 most important things for Q2?
You: Launch partner portal, hit $2M ARR, hire 3 engineers, reduce churn to 2%
Claude: Let me SMART-check these. "Hit $2M ARR" is a metric, not a Rock. What actions drive that number?
You: Signing 15 new enterprise deals
Claude: Better: "Close 15 new enterprise deals ($2M+ pipeline) by June 30"
Claude: [Validates all Rocks, assigns owners, creates tasks in ClickUp with milestones]
```

### Reviewing Scorecard Trends

```
You: /scorecard-review trends
Claude: [Analyzes 13 weeks of data]
Claude: 🔴 Demos booked: below goal 8 of 13 weeks, declining since Week 7.
        This correlates with the revenue miss — demos are the leading indicator.
        Recommendation: IDS this in your next L10.
```

## Data Sources

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](CONNECTORS.md).

This plugin is optimized for ClickUp but works with other project management tools via MCP.

**Included MCP connections:**
- Project tracker (ClickUp) for Rocks, Scorecard, Issues, To-Dos, and all EOS Lists
- Chat (Slack) for L10 recaps, reminders, and cascading messages
- Knowledge base (Notion) for supplementary documentation and process notes
- Office suite (Microsoft 365) for calendar integration and scheduling

**What makes this different from templates:**
- Templates give you empty structures. This plugin **actively facilitates** every EOS process.
- It pulls data, flags issues, validates Rocks, runs IDS, and creates To-Dos — all through conversation.
- It's an AI EOS Implementer that lives in your existing tools.
