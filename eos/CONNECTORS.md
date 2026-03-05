# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user connects in that category. For example, `~~project tracker` refers to ClickUp in this plugin.

Unlike other plugins in this collection, the EOS plugin is **ClickUp-first**: the EOS framework maps precisely to ClickUp's Space, List, and custom field model. ClickUp is required; all other connectors are optional.

## Connectors for this plugin

| Category | Placeholder | Included servers | Other options |
|----------|-------------|-----------------|---------------|
| Project tracker | `~~project tracker` | ClickUp | — (ClickUp required for EOS structure) |
| Chat | `~~chat` | Slack | Microsoft Teams |
