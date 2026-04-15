# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user connects in that category. For example, `~~project tracker` means ClickUp in this plugin, but the workflows can adapt to other tools with an MCP server.

Plugins are **tool-agnostic** — they describe workflows in terms of categories (chat, project tracker, knowledge base, etc.) rather than specific products. The `.mcp.json` pre-configures specific MCP servers, but any MCP server in that category works.

## Connectors for this plugin

| Category | Placeholder | Included servers | Other options |
|----------|-------------|-----------------|---------------|
| Project tracker | `~~project tracker` | ClickUp | Asana, Linear, Jira, monday.com |
| Chat | `~~chat` | Slack | Microsoft Teams, Discord |
| Knowledge base | `~~knowledge base` | Notion | Confluence, Guru, Coda |
| Calendar | `~~calendar` | Microsoft 365 | Google Calendar |
| Office suite | `~~office suite` | Microsoft 365 | — |

## ClickUp-specific notes

This plugin is optimized for ClickUp and uses ClickUp-specific features like:
- **Spaces** — top-level containers for EOS departments/teams
- **Folders** — group related Lists (e.g., all Rocks under one Folder)
- **Lists** — individual trackers (e.g., Q1 2026 Rocks, Weekly Scorecard)
- **Custom Fields** — structured data (measurables, owners, on/off track status)
- **Goals** — native goal-tracking for Rocks and annual targets
- **Dashboards** — visual Scorecard and Rock progress views
- **Docs** — V/TO, process documentation, L10 meeting notes
