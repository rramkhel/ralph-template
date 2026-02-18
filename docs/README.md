# docs/

Sprint docs and planning files live here. This folder is typically gitignored (local only) — sprint docs inform Claude Code's work but don't ship to GitHub.

## Structure

```
docs/
├── sprint-1-milestone.md       # Milestone overview
├── sprint-1.1-setup.md         # Detailed implementation for phase 1
├── sprint-1.2-core.md          # Detailed implementation for phase 2
├── ...
└── archive/                    # Completed sprints go here
    ├── sprint-0-milestone.md
    └── ...
```

## How sprint docs get here

1. Plan with Claude Browser
2. Claude Browser generates sprint docs
3. Save them in this folder
4. Claude Code reads them during execution

## Archiving

When a full milestone is complete (all sub-sprints done), move everything for that milestone into `archive/`. Keeps the root of `docs/` clean — only active sprint docs stay here.
