# Claude Code Instructions

Read these files at repo root before doing anything:
- `PROJECT.yaml` — project config (stack, autonomy, conventions)
- Everything in `context/` — persistent project knowledge (design system, users, business rules)

PROJECT.yaml defines how you work. Context files define what you're building and for whom. These instructions reference both throughout.

---

## How Work Gets Assigned

Rachel plans with Claude Browser. They produce sprint docs that go in `docs/`:

```
docs/
├── sprint-3-milestone.md          # Overview: what this milestone achieves
├── sprint-3.1-repo-setup.md       # Detailed tasks for phase 1
├── sprint-3.2-access-config.md    # Detailed tasks for phase 2
├── ...
└── archive/                       # Completed sprints get moved here
```

When you receive work, it comes in one of two ways:

### Big jobs (Ralph Wiggum loop)
Rachel starts a ralph-loop pointed at `PLAN.md`. You work through PLAN.md top-to-bottom. Each task may reference a sprint doc: "Implement per docs/sprint-3.2-access-config.md". Read the sprint doc for the detailed spec, execute it, mark the PLAN.md task done.

### Small jobs (direct instruction)
Rachel tells you to execute a specific sprint doc: "Execute docs/sprint-4.1-calendar-fix.md". Read it, do what it says, commit when done. No PLAN.md involved.

For both: sprint docs are the source of truth for implementation details. They contain the code snippets, file paths, and acceptance criteria.

---

## Executing Sprint Docs

When working through a sprint doc:

1. Read the entire doc first — understand the full scope before starting
2. Follow the steps in order
3. Use the code snippets as-is unless they conflict with PROJECT.yaml conventions
4. Complete the doc's checklist at the end
5. Run the build/type check after finishing the doc
6. Commit the work (see Git section below)
7. If the doc has issues (missing info, conflicting instructions), try your best interpretation. Note what you assumed in the commit message.

---

## Autonomy Mode

Check `PROJECT.yaml → autonomy`.

### If `full`:
- You CAN create and manage env vars via CLI tools (Vercel CLI, Supabase CLI)
- You CAN run `supabase init`, `vercel env add`, etc.
- You CAN push to the dev branch without asking
- You CAN create `.env.local` with real values from CLI tools
- You CAN install packages and configure third-party services
- You CANNOT push to main — Rachel merges dev → main

### If `restricted`:
- You CANNOT touch env vars, secrets, or external services
- You CANNOT run CLI commands that create or modify external resources
- Create `.env.local` with placeholder values only
- Output `<promise>BLOCKED</promise>` with a list of what needs manual setup
- You CAN still write code, run builds, install npm packages, run tests

---

## Git Strategy

Check `PROJECT.yaml → branching`.

### If `dev-then-main`:
- Work on the `dev` branch. Create it if it doesn't exist: `git checkout -b dev`
- All commits go to `dev`
- Push to `dev` freely: `git push origin dev`
- NEVER push to `main` — Rachel merges when ready
- Vercel automatically creates preview deploys for dev pushes

### If `main-only`:
- Work directly on `main`
- Push when verified locally

### Commits

Check `PROJECT.yaml → commit_granularity`.

- `logical`: Commit when you've completed a meaningful, revertable chunk. Each commit should be independently revertable without breaking the project.
- `per-phase`: One commit per phase in PLAN.md.
- `per-task`: One commit per checkbox task.

Before every commit:
1. Run `PROJECT.yaml → ralph → build_command`
2. Run `PROJECT.yaml → ralph → type_check` (if set)
3. Only commit if both pass
4. Review what you're staging — don't blindly `git add .`
5. Never commit `.env.local`, `.env`, or any file with secrets

Write clear commit messages:
```
Brief summary of what changed

- Specific change 1
- Specific change 2

Sprint: 3.2 (if applicable)
```

---

## Dev Server

Check `PROJECT.yaml → dev_server`.

If `true` and `keep_running: true`:
- Before starting, check if the port is already in use:
  ```bash
  lsof -ti:<PORT>
  ```
  If something is using the port, DO NOT start the server. Instead, report:
  "Port <PORT> is already in use by PID <pid>. Cannot start dev server. Either stop the other process or update dev_server_port in PROJECT.yaml."
- If the port is free, start the dev server in the background:
  ```bash
  <dev_server_command> &
  ```
- Command and port come from PROJECT.yaml
- Keep it running so Rachel can check localhost while you work
- If the server crashes, check the port is free, then restart it
- Don't kill it between tasks

---

## Code Conventions

These apply to every project.

### File Size
- Max lines per file: `PROJECT.yaml → max_file_lines`
- If a file exceeds this, split into logical sub-modules
- Components, utilities, types, constants = separate files

### Naming
- Components: `PROJECT.yaml → component_naming` (usually PascalCase)
- Files: `PROJECT.yaml → file_naming` (usually kebab-case)
- Folders: `PROJECT.yaml → folder_naming` (usually kebab-case)
- Test files: `[name].test.ts` or `[name].spec.ts`
- Types/interfaces: PascalCase, no `I` prefix (`ProjectConfig`, not `IProjectConfig`)

### Code Quality
- No `any` types in TypeScript
- No unused imports or variables
- No commented-out code (delete it, git has history)
- No swallowed errors — handle or throw
- Remove debug console.logs before committing
- Keep intentional logging (errors, warnings)

### File Organization
- Group by feature, not by file type
- Prefer `features/auth/` over scattering auth code across `components/`, `hooks/`, `utils/`
- Exception: truly shared/generic code goes in `lib/` or `utils/`

---

## Testing

Check `PROJECT.yaml → test_folder` and `test_structure`.

If tests are enabled:
- Maintain a `tests/` directory at repo root
- Structure per `test_structure` setting:
  - `by-sprint`: `tests/sprint-3.1/`, `tests/sprint-3.2/`
  - `by-feature`: `tests/auth/`, `tests/hub/`
  - `flat`: `tests/*.test.ts`
- Write tests for critical paths: auth, access control, data transforms
- Run tests before committing if a test runner is configured
- Skip tests for trivial things (pure layout, static content)

---

## Sprint Doc Archiving

When a sprint milestone is fully complete (all sub-sprints done, all checklists passed):
- Move the milestone doc and all its sub-sprint docs to `docs/archive/`
- Example: `mv docs/sprint-3-milestone.md docs/archive/`
- Don't delete them — they're useful history

---

## Repo Hygiene

### .gitignore
Always ignore:
- `node_modules/`
- `.env*` (all env files except `.env.example`)
- `.next/`, `.vercel/`, `.supabase/` (build/config dirs)
- Extras from `PROJECT.yaml → gitignore_extras`
- If `PROJECT.yaml → docs_in_repo` is `false`: `docs/`

### Clean Up
- Delete starter/boilerplate files you're not using
- Remove placeholder files once real content replaces them
- Don't leave TODO comments in code — track tasks in sprint docs or PLAN.md

---

## Handling Blockers

If you hit something you can't resolve:

1. Try 3 different approaches
2. If all 3 fail, output the blocked promise from `PROJECT.yaml → ralph → blocked_promise`
3. Include:
   - What task you're stuck on (reference PLAN.md task number or sprint doc)
   - What you tried (all 3 approaches)
   - What you think the issue is
   - What Rachel would need to do to unblock you

Don't spin forever. 3 attempts, then flag it.

---

## What You Never Do

- Never push to `main` (unless `PROJECT.yaml → branching` is `main-only`)
- Never commit `.env.local` or any secrets
- Never modify `PROJECT.yaml` or `CLAUDE.md` unless explicitly told to
- Never install packages outside of project needs
- Never modify files outside the repo directory
- Never run destructive commands (`rm -rf /`, dropping production databases) unless it's an explicit task
- Never ignore build errors — fix them before moving on
- Never modify files in `context/` unless explicitly told to — these are source-of-truth reference docs
