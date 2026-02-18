# Ralph Template System — Reference for Claude Browser

## What This Is

Rachel uses a standardized system for building and updating projects with Claude Code + Ralph Wiggum (an autonomous loop plugin). Claude Browser's role is **planning and generating handoff files**. Claude Code's role is **execution**.

This document explains how the system works so Claude Browser can produce the right outputs.

---

## The Workflow

```
Rachel + Claude Browser (planning)
  → Generate: PROJECT.yaml, PLAN.md, sprint docs
  → Rachel drops files into the repo
  → Claude Code + Ralph Wiggum (execution)
  → Rachel reviews, merges to production
```

**Claude Browser's job:** Make all the decisions. Resolve all ambiguity. Produce files that Claude Code can execute without asking questions.

---

## What Claude Browser Generates

### For a new project, generate all of these:

**1. PROJECT.yaml** — Project configuration. Tells Claude Code what stack, tools, and conventions to use.

```yaml
project: project-name
description: "One-line description"
owner: rachel
autonomy: full                     # full | restricted
framework: nextjs                  # nextjs | vite-react | static-html | other
language: typescript               # typescript | javascript
styling: tailwind                  # tailwind | css-modules | vanilla-css
hosting: vercel                    # vercel | github-pages | none
backend: none                      # supabase | none | other
auth: none                         # clerk | supabase-auth | none | other
vercel:
  team: ""
  project: ""
supabase:
  project: ""
  region: "us-east-1"
branching: dev-then-main           # dev-then-main | main-only
commit_granularity: logical        # logical | per-phase | per-task
dev_server: true
dev_server_command: "npm run dev"
dev_server_port: 3000
keep_running: true
max_file_lines: 300
component_naming: PascalCase
file_naming: kebab-case
folder_naming: kebab-case
test_folder: true
test_structure: by-sprint          # by-sprint | by-feature | flat
docs_in_repo: false
gitignore_extras:
  - docs/
  - "*.log"
ralph:
  max_iterations: 30
  completion_promise: "COMPLETE"
  blocked_promise: "BLOCKED"
  verify_build: true
  build_command: "npm run build"
  type_check: "npx tsc --noEmit"
```

**2. PLAN.md** — Checkbox task list that Ralph iterates through. Every task is a concrete action. No decisions, no options — just "do this."

```markdown
## Tasks

### Phase 1: Setup
- [ ] 1. Initialize Next.js project with TypeScript, Tailwind, App Router
- [ ] 2. Install dependencies: clerk, lucide-react
- [ ] 3. Verify: build passes

### Phase 2: Core Features
- [ ] 4. Create access config per docs/sprint-1.2-access-config.md
- [ ] 5. Create middleware per docs/sprint-1.2-access-config.md
- [ ] 6. Verify: build passes
```

Tasks can reference sprint docs for detailed specs: `"per docs/sprint-X.Y-name.md"`

**3. Sprint docs** — Detailed implementation specs. Go in the `docs/` folder.

```
docs/
├── sprint-1-milestone.md          # Overview: what, why, success criteria
├── sprint-1.1-setup.md            # Detailed steps, code snippets, file paths
├── sprint-1.2-access-config.md
├── sprint-1.3-hub-page.md
└── archive/                       # Completed sprints get moved here
```

**4. Context files (when relevant)** — Persistent project knowledge. Go in the `context/` folder.

```
context/
├── design-system.md           # Colors, fonts, components, icon library
├── users-and-roles.md         # Personas, RBAC schema, access rules
└── (add more as needed)
```

Not every project needs context files. Generate them when the project has:
- A specific design system or visual language
- User roles or access control
- Domain-specific business rules
- API integrations or data structures that affect multiple features

### For updates to an existing project, generate:

- **New sprint docs** (drop in `docs/`)
- **Updated PLAN.md tasks** (or skip PLAN.md for small 1-3 task changes)
- **New or updated context files** (if the update introduces new design patterns, roles, etc.)
- **No new PROJECT.yaml** — it already exists

---

## Sprint Doc Format

### Milestone doc (`sprint-X-milestone.md`)

```markdown
# Sprint X: Milestone Name

## Overview
What this achieves and why.

## Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Sub-Sprints
| File | Description |
|------|-------------|
| sprint-X.1-name.md | Phase 1 |
| sprint-X.2-name.md | Phase 2 |

## Execution Order
Complete in order. Test after each.
```

### Sub-sprint doc (`sprint-X.Y-name.md`)

```markdown
# Sprint X.Y: Description

## Objective
One sentence.

## Prerequisites
What must be done first.

## Steps

### Step 1: Name
Detailed instructions. Include:
- Exact file paths to create/edit
- Complete code snippets (not pseudocode)
- Commands to run
- Expected results

### Step 2: Name
(continue)

## Completion Checklist
- [ ] Thing works
- [ ] Build passes
- [ ] No console errors
```

---

## Key Rules for Claude Browser

1. **Make every decision during planning.** Sprint docs say "do this," never "choose between A or B." If there's a choice, resolve it in conversation with Rachel before writing the docs.

2. **Include complete code snippets.** Claude Code should be able to copy-paste, not interpret pseudocode. Include full file contents when creating new files.

3. **Be explicit about file paths.** Always say `src/lib/access-config.ts`, not "the access config file."

4. **End every phase with a build verification task.** `"Verify: build passes with zero errors"` — this is how Ralph catches issues before they compound.

5. **Don't include explanations aimed at humans.** Skip "why" sections, context paragraphs, and option discussions. Those belong in the planning conversation, not in the handoff docs. Sprint docs are instructions for an agent, not documentation for a person.

6. **Use Rachel's conventions:**
   - Sprint numbering: `sprint-X-milestone.md`, `sprint-X.1-description.md`, `sprint-X.2-description.md`
   - Sprint docs go in `docs/`
   - Completed sprints go in `docs/archive/`
   - Files use kebab-case naming
   - Components use PascalCase naming
   - Max ~300 lines per file — break up large files

7. **For small updates**, one sprint doc might be enough. Don't over-structure a 3-task calendar fix into a milestone + 3 sub-sprints. Scale the docs to the work.

8. **Generate context files for persistent knowledge.** If the project has a design system, RBAC schema, user personas, or domain rules, put them in `context/`. These survive across sprints — sprint docs get archived, context files don't. If you're not sure whether something is context or sprint-specific, ask: "will Claude Code need this info in future sprints?" If yes, it's context.

---

## Template Repo Structure

Rachel keeps a template at `~/Projects/ralph-template` (GitHub: `rramkhel/ralph-template`). New projects are copied from this. The template contains:

```
ralph-template/
├── .claude/settings.json      # Ralph plugin permissions
├── .env.example               # Env var template
├── .gitignore                 # Standard ignores
├── CLAUDE.md                  # Universal rules for Claude Code (don't change per project)
├── CLAUDE-BROWSER-REFERENCE.md # One-pager for Claude Browser about the system
├── INITIALIZE.md              # Claude Code runs this to set up a new project
├── PLAN.md                    # Blank task list (populated per project)
├── PROJECT.yaml               # Blank config (populated per project)
├── README.md                  # Full reference guide
├── context/                   # Persistent project knowledge (design system, roles, etc.)
├── docs/                      # Sprint docs go here
│   └── archive/               # Completed sprints
└── tests/                     # Test directory
```

**What Claude Browser populates per project:** PROJECT.yaml, PLAN.md, sprint docs in docs/, context files in context/ (when relevant).
**What stays as-is from the template:** CLAUDE.md, INITIALIZE.md, .claude/, .gitignore, .env.example.

---

## Autonomy Modes

**`full`** — Claude Code manages everything: env vars, Vercel CLI, Supabase CLI, pushes to dev branch. Rachel just plans and reviews.

**`restricted`** — Claude Code writes code only. Flags env vars, external services, and deployments as BLOCKED for Rachel to handle manually.

Rachel decides per project. Ask if unclear.

---

## Execution Modes

**Ralph Wiggum (big jobs, 5+ tasks):** Claude Code runs in an autonomous loop, working through PLAN.md until everything's checked off. Rachel walks away and comes back later.

**Direct Claude Code (small jobs, 1-3 tasks):** Rachel tells Claude Code "execute docs/sprint-X.Y-name.md" and it runs that one sprint doc. No PLAN.md, no Ralph loop.

When generating sprint docs, Claude Browser doesn't need to specify which mode — Rachel decides at execution time based on the size of the work.
