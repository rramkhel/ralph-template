# ralph-template

A template repo for autonomous development with Claude Code and Ralph Wiggum. Plan with Claude Browser, hand off to Claude Code, walk away.

---

## What This Is

A standardized project template that makes it easy to go from "I have an idea" to "it's built" with minimal manual intervention. The workflow:

1. **Plan** — Chat with Claude Browser about what you want to build or change
2. **Generate** — Claude Browser produces sprint docs and a PLAN.md
3. **Hand off** — Drop the files in the repo
4. **Execute** — Claude Code (with Ralph Wiggum) builds it autonomously
5. **Review** — Come back, check localhost, merge to production when happy

This works for both **new projects** (full build from scratch) and **updates to existing projects** (new sprint docs for changes).

---

## First Time Setup

You only do this once, ever.

### 1. Install Ralph Wiggum plugin

Open Claude Code in any directory:
```bash
claude
```

Inside Claude Code:
```
/plugin
→ Discover → search "ralph-wiggum" → install with global scope
```

Restart Claude Code after install.

### 2. Install jq (Ralph dependency)

```bash
brew install jq
```

### 3. Clone this template repo

```bash
git clone https://github.com/rramkhel/ralph-template.git ~/Projects/ralph-template
```

This is your reference copy. You'll copy from it when starting new projects.

### 4. Verify Ralph works

```bash
claude
/help
```

You should see `ralph-loop` in the command list.

---

## Starting a New Project

### Step 1: Plan with Claude Browser

Open Claude Browser and hash out what you're building. Make all the decisions — framework, stack, hosting, features, architecture. The goal is zero ambiguity.

When the plan is solid, ask Claude Browser to generate:
- **PROJECT.yaml** — filled in for this specific project
- **PLAN.md** — complete task list with checkboxes
- **Sprint docs** — milestone overview + detailed sprint instructions

### Step 2: Create the project from template

```bash
# Copy template to new project
cp -r ~/Projects/ralph-template ~/Projects/my-new-project
cd ~/Projects/my-new-project

# Remove template's git history
rm -rf .git
```

### Step 3: Drop in generated files

Replace these files with the ones Claude Browser generated:
- `PROJECT.yaml` (replace the template version)
- `PLAN.md` (replace the blank template)
- Put sprint docs in `docs/`:
  ```
  docs/
  ├── sprint-1-milestone.md
  ├── sprint-1.1-setup.md
  ├── sprint-1.2-core.md
  └── ...
  ```

### Step 4: Initialize

Open Claude Code in the project directory:
```bash
cd ~/Projects/my-new-project
claude
```

Tell Claude Code:
```
Read INITIALIZE.md and execute it. This is a new project.
```

Claude Code will:
- Verify all prerequisites (Node, git, CLI tools)
- Create the GitHub repo
- Set up the framework (Next.js, Vite, etc.)
- Configure hosting and backend (if autonomy is full)
- Make the first commit and push to dev

### Step 5: Run Ralph (for big builds)

After initialization, start the autonomous loop:

```
/ralph-wiggum:ralph-loop \
  "Read PROJECT.yaml and CLAUDE.md. Work through PLAN.md top-to-bottom. \
   For each unchecked task: if it references a sprint doc, read that doc \
   for detailed specs. Implement the task, verify the build passes, \
   mark it [x] in PLAN.md. Commit at logical points per CLAUDE.md rules. \
   Keep the dev server running so Rachel can check localhost. \
   If blocked after 3 attempts, output <promise>BLOCKED</promise> \
   with details. When all tasks are done and build is clean, \
   output <promise>COMPLETE</promise>." \
  --completion-promise "COMPLETE" \
  --max-iterations 30
```

Then walk away.

### Step 6: Review and go live

When Ralph finishes (or you come back):
1. Check PLAN.md — are all tasks checked?
2. Check localhost — does it look right?
3. Check git log — do the commits look clean?
4. If happy, merge to production:
   ```bash
   git checkout main
   git merge dev
   git push origin main
   ```

---

## Updating an Existing Project

Same workflow, smaller scope.

### Step 1: Plan the change with Claude Browser

"I need to change the calendar on this site" or "add a new page" or whatever.

### Step 2: Claude Browser generates sprint docs

Even for small changes, use the sprint doc format:
```
docs/
├── sprint-4-milestone.md       # "Calendar fix + new events page"
├── sprint-4.1-calendar-fix.md  # Detailed steps
└── sprint-4.2-events-page.md   # Detailed steps
```

You can also ask Claude Browser to update PLAN.md with new tasks, or just skip PLAN.md for small changes.

### Step 3: Hand off

Drop the new sprint docs in `docs/`. Then either:

**For big changes (5+ tasks):** Update PLAN.md and run Ralph.

**For small changes (1-3 tasks):** Just tell Claude Code directly:
```bash
claude
```
```
Execute docs/sprint-4.1-calendar-fix.md
```

No Ralph needed for small stuff.

### Step 4: Review and merge

Same as before — check localhost, check git log, merge when happy.

---

## File Reference

| File | What It Does | Who Creates It |
|------|-------------|----------------|
| `PROJECT.yaml` | Project config — stack, autonomy, conventions | Claude Browser during planning |
| `CLAUDE.md` | Universal rules Claude Code follows | Template (rarely edit this) |
| `PLAN.md` | Task checklist for Ralph to execute | Claude Browser during planning |
| `INITIALIZE.md` | Setup script for new projects | Template (don't edit) |
| `.claude/settings.json` | Ralph plugin permissions | Template (don't edit) |
| `.gitignore` | Git ignore rules | Template + PROJECT.yaml extras |
| `.env.example` | Documents required env vars | Claude Code during setup |
| `README.md` | Project readme (you're reading the template's) | Claude Code during setup |
| `context/*.md` | Persistent project knowledge (design, roles, rules) | Claude Browser during planning |

### Directories

| Directory | What's In It | Gitignored? |
|-----------|-------------|-------------|
| `docs/` | Sprint docs, milestone docs | Yes (local only) |
| `docs/archive/` | Completed sprint docs | Yes (local only) |
| `context/` | Design system, user roles, business rules | No (ships with repo) |
| `tests/` | Test files | No |
| `.claude/` | Claude Code settings | No |

---

## PROJECT.yaml Quick Reference

The config file that makes each project unique. Full documentation is inline in the file itself. Key fields:

| Field | Values | What It Controls |
|-------|--------|-----------------|
| `autonomy` | `full` / `restricted` | Can Claude Code manage env vars, external services, push to dev? |
| `framework` | `nextjs` / `vite-react` / `static-html` / `other` | What gets installed during init |
| `hosting` | `vercel` / `github-pages` / `none` | Where it deploys |
| `backend` | `supabase` / `none` / `other` | Backend setup |
| `auth` | `clerk` / `supabase-auth` / `none` | Auth provider |
| `branching` | `dev-then-main` / `main-only` | Git workflow |
| `commit_granularity` | `logical` / `per-phase` / `per-task` | How often to commit |
| `docs_in_repo` | `true` / `false` | Whether docs/ pushes to GitHub |

---

## Sprint Doc Format

When planning with Claude Browser, sprint docs should follow this structure:

### Milestone doc (`sprint-X-milestone.md`)
```markdown
# Sprint X: Milestone Name

## Overview
What this milestone achieves.

## Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Sub-Sprints
| File | Description |
|------|-------------|
| sprint-X.1-name.md | Phase 1 |
| sprint-X.2-name.md | Phase 2 |

## Execution Order
Complete each sub-sprint in order.
```

### Sub-sprint doc (`sprint-X.Y-name.md`)
```markdown
# Sprint X.Y: Description

## Objective
What this sub-sprint does.

## Prerequisites
What must be done before this.

## Steps
### Step 1: Thing
(Detailed instructions, code snippets, file paths)

### Step 2: Thing
(More details)

## Completion Checklist
- [ ] Item 1 works
- [ ] Item 2 works
- [ ] Build passes
```

**Key rule:** Sprint docs should contain decisions, not options. By the time a sprint doc is written, all "should we do A or B?" questions are resolved. The doc says "do A" and gives the code.

---

## Ralph Wiggum Reference

### How it works
Ralph intercepts Claude Code's exit attempts and re-feeds the original prompt. Each iteration, Claude sees the current state of the filesystem (including checked-off tasks in PLAN.md) and picks up where it left off.

### The command
```
/ralph-wiggum:ralph-loop "<prompt>" --max-iterations N --completion-promise "TEXT"
```

| Parameter | What It Does | Always Set? |
|-----------|-------------|-------------|
| `<prompt>` | What Claude should do | Yes (required) |
| `--max-iterations` | Safety cap on loops | **YES — always set this** |
| `--completion-promise` | Text that means "truly done" | Recommended |

### Safety
- Always use `--max-iterations`. Without it, Ralph loops forever.
- Start with `--max-iterations 10` for your first test, increase after.
- Expected token cost: $5-15 for a medium project build.
- Ctrl+C to stop Ralph at any time.

### When to use Ralph vs. direct Claude Code
- **10+ tasks, building from scratch:** Ralph
- **1-3 tasks, quick update:** Direct Claude Code ("execute this sprint doc")
- **Exploration / not sure what to build yet:** Don't use either — stay in Claude Browser

---

## Workflow Cheat Sheet

### New project
```
Plan with Claude Browser
  → Generate PROJECT.yaml + PLAN.md + sprint docs
  → Copy template: cp -r ~/Projects/ralph-template ~/Projects/new-thing
  → Drop in generated files
  → claude → "Read INITIALIZE.md and execute it"
  → /ralph-wiggum:ralph-loop "..." --max-iterations 30
  → Walk away
  → Come back, check localhost, merge to main
```

### Update existing project
```
Plan with Claude Browser
  → Generate new sprint docs
  → Drop in docs/
  → claude → "Execute docs/sprint-4.1-whatever.md"
  → Check localhost, merge to main
```

### Big update to existing project
```
Same as above, but also update PLAN.md with new tasks
  → Use Ralph for execution instead of direct Claude Code
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Ralph not found | Restart Claude Code after installing the plugin |
| Permission errors | Check `.claude/settings.json` has the Ralph bash permission |
| Ralph loops forever | You forgot `--max-iterations`. Ctrl+C to stop. |
| Ralph exits early | Make completion criteria clearer in your prompt |
| Build failures stacking up | Ctrl+C, fix manually, restart Ralph |
| Token burn | Reduce `--max-iterations`, break work into smaller sprints |
| jq not found | `brew install jq` |
| Claude Code ignores conventions | Check that CLAUDE.md and PROJECT.yaml are in repo root |
| Vercel/Supabase CLI not working | Run `vercel login` or `supabase login` to re-authenticate |

---

## Updating the Template

This template repo is your own — modify it however you want. If you change conventions, update `CLAUDE.md`. If you add new stack options, update `PROJECT.yaml` and `INITIALIZE.md`.

To pull in changes across existing projects, just copy the updated `CLAUDE.md` into the project. `PROJECT.yaml` is project-specific so it stays as-is.
