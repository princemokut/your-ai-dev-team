# Setup walkthrough — Your AI Dev Team

Step-by-step for getting the agent team running against a real project. Copy-paste-friendly, share with a friend, follow yourself first to make sure it works.

> **First-time users: do this in a NEW or EMPTY project.** The bootstrap creates files at your current directory and writes a `.claude/settings.json` with permission rules. Use a throwaway test project until you've seen what the scaffold does end-to-end. Install into your real product only once you understand the moving parts.

---

## Prerequisites

- Node.js 20+ installed (`node --version` to check)
- Claude Code CLI installed and authenticated (`claude --version` to check; if missing, install from https://claude.com/claude-code)
- A Claude Pro / Max / Team subscription (recommended — cheaper) OR an Anthropic API key
- About 10-15 minutes for the bootstrap itself, then 15-40 minutes for your first feature build

---

## Step 1 — Create a Next.js project to install into

```bash
cd ~/source   # or wherever you keep projects
npx create-next-app@latest recapkeeper
```

When create-next-app asks **"Would you like to use the recommended Next.js defaults?"** pick **"Yes, use recommended defaults"**. That gives you TypeScript + ESLint + Tailwind + App Router + NO `src/` directory + AGENTS.md, which is what this scaffold expects. Code lives at project root (`app/`, `components/`, `lib/`, etc.) — the same convention Vercel ships in their templates and Cal.com, T3-stack, and other production Next.js apps use.

Verify Next.js works before you install anything else:

```bash
cd recapkeeper
npm run dev
```

Visit http://localhost:3000, confirm the Next.js welcome page renders. Kill the server (Ctrl+C).

Now install the deps the V1 bootstrap assumes are already present:

```bash
# Test stack (V1 QA agent writes tests against Vitest, not Jest — better Next.js App Router fit)
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event

# Runtime deps for the auth_local_session starter story
npm install better-sqlite3 bcryptjs zod
npm install -D @types/better-sqlite3 @types/bcryptjs
```

Why up-front and not let the agents install: `.claude/settings.json` puts `Bash(npm install:*)` in the deny list. Agents that need a package will flag it in `dev-agent-team/handoffs/<agent>/blockers/` and stop rather than install it themselves — that's the contract. Installing the known-needed set now keeps the first run from blocking on it.

`better-sqlite3` is a native module — needs Python 3 and a C compiler. macOS: usually pre-installed. Linux: `apt install python3 build-essential`. Windows: use WSL.

Also add the local SQLite files to `.gitignore` before you run anything (the V1 spec ships with this baked in, but if your starting `.gitignore` is barebones, append it now):

```bash
echo '\n# SQLite local DB\n*.db\n*.db-shm\n*.db-wal' >> .gitignore
```

---

## Step 2 — Install the agent team via the bootstrap prompt

Still inside the `recapkeeper` directory, start Claude Code:

```bash
claude
```

Once Claude Code is running, **paste the entire contents of `bootstrap-prompt.md`** from this repo (https://github.com/princemokut/your-ai-dev-team — adjust to the actual public URL). The bootstrap will:

1. **Print a preview** of what it's about to do (files it'll create, time estimate, your workflow after).
2. **Verify your current working directory** — print the install path and ask you to type `yes` to proceed or `abort` to back out. This is the cwd check that prevents installing files in the wrong subdir.
3. **Ask you 7 questions, one at a time.**

### Answer the 7 questions

```
Q1. Project name:                  RecapKeeper
Q2. Backend stack:                 nextjs-fullstack
Q3. Frontend stack:                (auto-set to "next", skipped)
Q4. Database:                      sqlite
Q5. Include mobile engineer agent: no
Q6. Include devops engineer agent: no
Q7. Product context:               recap
```

**Notes on the answers:**

- **Q2 `nextjs-fullstack`** — means Next.js App Router serves both backend AND frontend in the same project. Backend agent will own `/app/api/` and `lib/`; frontend agent will own `/app/(routes)` and `/components`. Zod is recommended for input validation.
- **Q4 `sqlite`** — RecapKeeper is local-first; SQLite is the right call. If you're installing for a different product, pick what your stack uses.
- **Q7 `recap`** — uses RecapKeeper context as a pre-filled placeholder in the CEO skill. If this is your real product, pick `custom` instead and answer the three follow-up questions (one-sentence description, target user, key differentiator).

After all 7 answers, the bootstrap will restate them and ask you to type `confirm`.

### File generation

The bootstrap writes 23 files (24 if you picked MOBILE=yes, 25 if also DEVOPS=yes):

**At project root** (5 files):
- `CLAUDE.md`
- `.claude/skills/ceo/SKILL.md`
- `.claude/skills/tpm/SKILL.md`
- `.claude/skills/prd/SKILL.md`
- `.claude/settings.json` (with the deny/allow permissions baked in)

**In `dev-agent-team/` subdir** (16 files):
- `runner.js`, `config.js`
- `prompts/architect.md`, `prompts/backend.md`, `prompts/frontend.md`, `prompts/qa.md`, `prompts/security.md`
- `features/auth_local_session.md`, `features/stories.md`, `features/stories-backlog.md`, `features/pending-review.md`, `features/completed.md`
- `board/project-state.json`
- `learning/feedback.md`
- `utils/generate-repomap.js`
- `.env.example`

---

## Step 3 — Verify the structure

```bash
ls -la
```

You should see:
- Next.js stuff at root: `app/`, `components/`, `package.json`, `tsconfig.json`, `next.config.ts`
- The bootstrap additions at root: `CLAUDE.md`, `.claude/`
- The new subdir: `dev-agent-team/`

```bash
ls -la dev-agent-team/
```

Confirm: `runner.js`, `config.js`, `prompts/`, `features/`, `board/`, `learning/`, `utils/`, `.env.example`.

```bash
cat .claude/settings.json
```

Confirm the permissions config has `deny` rules for `Bash(npm install:*)`, `Bash(curl * | bash)`, `Edit(package.json)`, etc.

### Auth for the runner — API key recommended (June 15, 2026 billing change)

The runner spawns the `claude` CLI as a subprocess for every agent. The CLI picks its auth mode from your environment: if `ANTHROPIC_API_KEY` is set, it bills against your Anthropic API account; if not, it falls back to whatever Claude Code subscription you're logged into on the machine.

**Why API key is the recommended path now:**

Anthropic's 2026-06-15 billing change moved `claude -p` (the non-interactive headless mode the runner uses), the Agent SDK, Claude Code GitHub Actions, and third-party Agent SDK clients out of the regular subscription usage pool and into a separate per-user monthly credit pool, metered at standard API rates:

| Plan | Agent SDK credit |
|------|------------------|
| Pro | $20 |
| Max 5x | $100 |
| Max 20x | $200 |
| Team Standard / Premium | $20 / $100 |
| Enterprise Premium seat | $200 |
| Enterprise Standard seat | not eligible |

When the credit runs out, headless requests **stop entirely** unless you've explicitly enabled "Usage Credits" (Settings → Usage → Enable + add a payment method). No rollover; credits reset each billing cycle.

Anthropic's own guidance from the [help center](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan): *"Teams running shared production automation should use Claude Platform with an API key for predictable pay-as-you-go billing."* That's the workload this runner enables, so API key is the path I now recommend.

**To set it up:**

```bash
cp dev-agent-team/.env.example dev-agent-team/.env
# Open dev-agent-team/.env, uncomment ANTHROPIC_API_KEY=, paste your key.
# Get a key at https://console.anthropic.com if you don't have one.
```

The runner picks it up automatically from `process.env`. On each agent run you'll see `auth: API key (ANTHROPIC_API_KEY)` in the log instead of `auth: subscription OAuth (Agent SDK credit pool)`.

**If you'd rather start on subscription for first-run validation:** that still works. Leave `.env` blank, log into Claude Code (`claude login`), and the runner falls back to your OAuth session. Just be aware that headless runs draw from the Agent SDK credit pool above, not your interactive usage pool. At ~$3.62 per feature, a Pro user gets roughly 5 features per month before the hard stop, Max 5x gets ~27, Max 20x gets ~55. Interactive `claude` in your terminal/IDE is unaffected and stays on the regular subscription pool.

---

## Step 4 — Sanity-check CLAUDE.md and the example spec

Open `CLAUDE.md`. Verify the tech stack section reflects your actual setup (Next.js + SQLite + TypeScript). Tighten anything that's vague.

Open `dev-agent-team/features/stories.md`. Find the `## STORY: auth_local_session` section — the bootstrap pre-populated it as the starter spec (local-only sign-in/sign-out with session cookies). All stories live as `## STORY:` sections in this one file; the runner extracts them by header. Read the section. If anything looks wrong for your stack, edit it in place before running.

---

## Step 5 — Run the first feature

From the project root (not from inside `dev-agent-team/`):

```bash
node dev-agent-team/runner.js auth_local_session
```

What you should see:

```
=== Dispatching story: auth_local_session ===
Project root: /Users/.../recapkeeper
Pipeline:     architect → backend → frontend → qa → security

[architect] (claude-opus-4-7) running...
  [architect] auth: subscription (filtered ANTHROPIC_API_KEY from spawn env)
[architect] complete.

[backend] (claude-sonnet-4-6) running...
[backend] complete.

[frontend] (claude-sonnet-4-6) running...
[frontend] complete.

[qa] (claude-sonnet-4-6) running...
[qa] complete.

[security] (claude-sonnet-4-6) running...
[security] complete.

✓ Story auth_local_session moved to dev-agent-team/features/pending-review.md
```

Total pipeline time: 15-40 minutes depending on Claude load and feature complexity. The Opus architect phase is the slowest single step.

---

## Step 6 — Verify the output

```bash
git status
```

Should show new files in `app/api/auth/`, `components/`, `lib/db/`, `__tests__/`, etc.

```bash
git diff
```

Read what the agents wrote. Look for:
- Backend: API routes for signin/signout, db helpers, bcrypt usage
- Frontend: signin page, protected home page, sign-out button
- QA: test files covering happy path + sad paths
- Security: any findings in `handoffs/security/`

Then test it:

```bash
npm run dev
```

Visit http://localhost:3000 — should redirect to `/signin` if the auth flow works. Try signing in.

```bash
npm test
```

Run the QA-written tests. They should pass.

---

## Common gotchas

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `claude: command not found` | Claude Code CLI not installed | Install from https://claude.com/claude-code |
| Bootstrap installed files in wrong dir | You ran `claude` from a subdir, not project root | The Phase 0 cwd check should have caught this. Re-run from project root. |
| `No story spec found` when running runner | Typo in story name, or spec doesn't exist | Check `ls dev-agent-team/features/` to see what specs exist |
| Agent stops with permission denial | `.claude/settings.json` `deny` rule caught something | Read the error, decide if it's a real attack vector or a legit op that needs to be in `allow` |
| Generated code doesn't compile | V1 runner has advisory-only verification (no `tsc` gate yet) | Run `npx tsc --noEmit` yourself to catch errors; the agent team will improve in subsequent posts |
| Pipeline hangs on one agent for >10 min | Claude is rate-limited or the model is slow | Wait it out, or Ctrl+C and re-run (state.json tracks progress) |

---

## What to report back (if you're validating for a friend)

If you're running this as a friend-validation pass, send the maintainer:

1. How long the full bootstrap took (cwd check → questions → file generation → final summary)
2. How long the first pipeline run took end-to-end
3. Whether `npm run dev` opened without errors after the run
4. Whether `npm test` passed
5. Any step where you got stuck or confused
6. Any error message you couldn't immediately fix

If it breaks, paste:
- The step you were on
- The exact error message
- `ls -la` of your project root and `ls -la dev-agent-team/`
- Contents of `.claude/settings.json`

---

## After your first successful run

You've got the pattern working. Next steps:

- **Generate your full product roadmap:** `/prd` (one-shot — populates `dev-agent-team/features/stories.md` and `stories-backlog.md` with 8-15 stories for your MVP)
- **Refine a story into a dev-ready spec:** `/tpm <story-name>`
- **Get strategic verdict on a feature:** `/ceo`
- **Build the story headlessly:** `node dev-agent-team/runner.js <story-name>`

The interactive skills (`/ceo`, `/tpm`, `/prd`) live at project root, so they work from anywhere in the repo. The runner lives in `dev-agent-team/` and should always be invoked from project root with the `dev-agent-team/runner.js` path prefix.
