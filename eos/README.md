# EOS Plugin

Run the **Entrepreneurial Operating System (EOS)** framework entirely inside ClickUp — no Ninety.io subscription required.

## What is EOS?

EOS is a complete business operating system used by thousands of companies. It provides simple, practical tools that get everyone in your organization:
- **Doing more of what they love** — clear ownership and rocks
- **Working toward the same goals** — shared scorecards and rocks
- **Having more fun** — structured meetings that actually resolve issues

## What this plugin does

| EOS Tool | What it tracks | ClickUp object |
|----------|---------------|----------------|
| **Rocks** | Quarterly priorities (3–7 per person/team) | Tasks in "Rocks" list |
| **Issues** | Problems to Identify, Discuss, Solve (IDS) | Tasks in "Issues" list |
| **To-Dos** | Weekly action items (7-day horizon) | Tasks in "To-Dos" list |
| **Scorecard** | Weekly leading-indicator measurables | Tasks in "Scorecard" list |

## Quick Start

1. **Connect ClickUp** — add your ClickUp MCP credentials
2. **Initialize** — run `/eos:start` to scaffold the EOS space and lists in ClickUp
3. **Run your first L10** — run `/eos:l10` to walk through a full Level 10 meeting

## Commands

| Command | What it does |
|---------|-------------|
| `/eos:start` | One-time setup: creates EOS space, lists, and custom fields in ClickUp |
| `/eos:rocks` | Review quarterly Rocks — surface Off Track items, add or update Rocks |
| `/eos:issues` | Run IDS on open Issues — facilitate Discuss, mark Solved |
| `/eos:scorecard` | Enter this week's actuals, see Green/Red status per measurable |
| `/eos:l10` | Run a full Level 10 meeting (segue → scorecard → rocks → to-dos → IDS → wrap-up) |

## EOS Concepts Glossary

- **Rock** — A 90-day priority. Must be specific, measurable, achievable, and owned by one person. Rocks are On Track, Off Track, or Done.
- **IDS** — Identify, Discuss, Solve. The EOS issue-resolution process: surface issues clearly, discuss root cause (not symptoms), then decide and assign.
- **Issue** — Anything impeding progress. Can be Departmental (one team) or Company-wide.
- **To-Do** — A weekly commitment due within 7 days. Always has an owner and a due date.
- **Scorecard** — A set of 5–15 weekly measurables (leading indicators) with a goal and an actual. Green = on track, Red = off track.
- **Level 10 (L10) Meeting** — The weekly EOS team meeting. Runs on a fixed agenda: check-in, scorecard, rock review, to-do review, issues IDS.
- **Quarter** — EOS runs in 90-day cycles (Q1: Jan–Mar, Q2: Apr–Jun, Q3: Jul–Sep, Q4: Oct–Dec).

## ClickUp Structure

After `/eos:start`, your ClickUp workspace will have:

```
Space: "EOS"
  ├── List: "Rocks"      (custom fields: Quarter, Owner, Status)
  ├── List: "Issues"     (custom fields: Type, Solved-By)
  ├── List: "To-Dos"     (custom fields: Owner — due date is built-in)
  └── List: "Scorecard"  (custom fields: Goal, Actual, Week, Status)
```
