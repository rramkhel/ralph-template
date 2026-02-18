# context/

Persistent project knowledge that Claude Code reads every session. Unlike sprint docs in `docs/` (which are temporary and get archived), these files live for the life of the project.

## What goes here

Add a markdown file for any category of knowledge that Claude Code needs across multiple sprints:

- **design-system.md** — Colors, fonts, spacing, component patterns, icon library
- **users-and-roles.md** — User personas, RBAC schema, access rules
- **business-rules.md** — Domain logic, constraints, edge cases
- **api-structure.md** — API endpoints, data shapes, integration details
- **brand-guidelines.md** — Voice, tone, copy conventions

## How it grows

When you notice you keep re-explaining something to Claude Code, add a file for it. No template changes needed — just create a new markdown file here.

## Who creates these files

- **Claude Browser** generates them during planning when relevant
- **Rachel** can add them manually anytime
- **Claude Code** should never modify these without explicit instructions
