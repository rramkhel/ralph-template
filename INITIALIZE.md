# INITIALIZE.md — New Project Setup

## What This Does

This file contains instructions for Claude Code to initialize a new project from the ralph-template. Give this file to Claude Code and it will handle everything — Ralph installation, repo creation, GitHub setup, and Vercel/Supabase wiring (if applicable).

---

## Instructions for Claude Code

Read this entire file, then execute each section in order. Mark each step done as you go. If anything fails, try 3 times, then report the issue as BLOCKED.

---

### Phase 0: Verify Prerequisites

- [ ] Verify Node.js is installed: `node --version` (need 18+)
- [ ] Verify npm is installed: `npm --version`
- [ ] Verify git is installed: `git --version`
- [ ] Verify GitHub CLI is installed: `gh --version`
  - If not: `brew install gh` (macOS)
  - Then authenticate: `gh auth login`
- [ ] Verify jq is installed: `jq --version`
  - If not: `brew install jq` (macOS)

### Phase 1: Install Ralph Wiggum Plugin

- [ ] Check if Ralph Wiggum is already installed: `/help` and look for `ralph-loop`
- [ ] If not installed:
  - Run `/plugin`
  - Select **Discover**
  - Search for `ralph-wiggum`
  - Install with **global** scope (so it's available in all repos)
  - Restart Claude Code session
- [ ] Verify Ralph is available: `/help` should list `ralph-loop`

### Phase 2: Verify CLI Tools (Based on PROJECT.yaml)

Read `PROJECT.yaml` and install/verify tools based on the stack config:

**If `hosting: vercel`:**
- [ ] Verify Vercel CLI: `vercel --version`
  - If not: `npm install -g vercel`
  - Authenticate: `vercel login`

**If `backend: supabase`:**
- [ ] Verify Supabase CLI: `supabase --version`
  - If not: `brew install supabase/tap/supabase` (macOS)
  - Authenticate: `supabase login`

**If `auth: clerk`:**
- [ ] No CLI needed — Clerk is configured via npm package and dashboard

### Phase 3: Create the Repository

- [ ] Read `PROJECT.yaml` for the project name
- [ ] Create project directory (if not already in one):
  ```bash
  mkdir ~/Projects/<project-name>
  cd ~/Projects/<project-name>
  ```
- [ ] Initialize git: `git init`
- [ ] Copy all template files into the project directory (PROJECT.yaml, CLAUDE.md, PLAN.md, .gitignore, .env.example, .claude/, docs/, tests/)
- [ ] Create GitHub repo:
  ```bash
  gh repo create rramkhel/<project-name> --private --source=. --push
  ```
- [ ] Create dev branch:
  ```bash
  git checkout -b dev
  git push -u origin dev
  ```

### Phase 4: Initialize Framework (Based on PROJECT.yaml)

Read `PROJECT.yaml → framework` and set up accordingly:

**If `nextjs`:**
- [ ] Run: `npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`
- [ ] Accept all defaults (TypeScript yes, ESLint yes, Tailwind yes, src/ yes, App Router yes, Turbopack yes)

**If `vite-react`:**
- [ ] Run: `npm create vite@latest . -- --template react-ts`
- [ ] Run: `npm install`
- [ ] Install Tailwind if `styling: tailwind`: `npm install -D tailwindcss @tailwindcss/vite`

**If `static-html`:**
- [ ] Create basic structure: `index.html`, `css/`, `js/`
- [ ] No build step needed

### Phase 5: Set Up Hosting (Based on PROJECT.yaml)

**If `hosting: vercel` and `autonomy: full`:**
- [ ] Link to Vercel: `vercel link` (or `vercel` to create new project)
- [ ] Set up environment variables via CLI if `.env.example` has entries:
  ```bash
  vercel env add <KEY> development < <(echo "<value>")
  vercel env add <KEY> preview < <(echo "<value>")
  vercel env add <KEY> production < <(echo "<value>")
  ```

**If `hosting: vercel` and `autonomy: restricted`:**
- [ ] Skip Vercel setup — Rachel will handle this manually

**If `hosting: github-pages`:**
- [ ] Enable in repo settings via `gh` CLI or note for Rachel

### Phase 6: Set Up Backend (Based on PROJECT.yaml)

**If `backend: supabase` and `autonomy: full`:**
- [ ] Initialize: `supabase init`
- [ ] Create project: `supabase projects create <project-name> --region <region>`
- [ ] Link: `supabase link --project-ref <ref>`
- [ ] Add Supabase env vars to `.env.local`

**If `backend: supabase` and `autonomy: restricted`:**
- [ ] Skip — Rachel will handle Supabase setup

**If `backend: none`:**
- [ ] Skip

### Phase 7: Set Up Auth (Based on PROJECT.yaml)

**If `auth: clerk`:**
- [ ] Install: `npm install @clerk/nextjs`
- [ ] Add placeholder env vars to `.env.example`:
  ```
  NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
  CLERK_SECRET_KEY=
  NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
  NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
  NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/
  ```
- [ ] If `autonomy: full`, populate `.env.local` with real keys if available via CLI
- [ ] If `autonomy: restricted`, leave as placeholders and note in BLOCKED output

**If `auth: supabase-auth`:**
- [ ] Supabase auth is included with Supabase setup — no extra install

**If `auth: none`:**
- [ ] Skip

### Phase 8: Verify & First Commit

- [ ] Ensure `.env.local` is in `.gitignore`
- [ ] If `PROJECT.yaml → docs_in_repo` is `false`: uncomment the `# docs/` line in `.gitignore` (remove the `# ` so it reads `docs/`)
- [ ] Create `docs/` and `docs/archive/` directories if they don't exist: `mkdir -p docs/archive`
- [ ] Create `context/` directory if it doesn't exist: `mkdir -p context`
- [ ] Run build: `npm run build` (or equivalent)
- [ ] Fix any errors
- [ ] Start dev server in background to verify it loads
- [ ] Commit:
  ```bash
  git add .
  git commit -m "Initialize project from ralph-template

  - Framework: <framework>
  - Hosting: <hosting>
  - Backend: <backend>
  - Auth: <auth>
  - Autonomy: <mode>"
  ```
- [ ] Push: `git push origin dev`

### Phase 9: Ready for Sprint Execution

- [ ] Verify PLAN.md has tasks (if it's still the blank template, output BLOCKED — Rachel needs to populate it during planning)
- [ ] If PLAN.md has tasks, begin executing them per CLAUDE.md rules
- [ ] If using Ralph, the ralph-loop command will handle iteration automatically

---

## After Initialization

The project is ready. From here, the workflow is:

1. **New features / milestones:** Rachel plans with Claude Browser → generates sprint docs → drops them in `docs/` → Claude Code executes
2. **Small updates:** Same flow, just smaller sprint docs
3. **Ralph for big jobs:** Use ralph-loop when there are 10+ tasks
4. **Direct Claude Code for small jobs:** Just tell it "execute docs/sprint-X.1-description.md" for quick changes
