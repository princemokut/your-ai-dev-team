# Your AI Dev Team — Bootstrap Prompt (V1)

Copy this entire file. Paste it into Claude Code at the **root of your own project directory**. Claude will ask seven questions and then write a working agent-team scaffold into your project.

> **⚠️ FIRST-TIME USERS: run this in a NEW or EMPTY project for the demo.** This bootstrap creates files at your current directory and writes a `.claude/settings.json` with permission rules. If you're just exploring the pattern, spin up a fresh project first (e.g. `npx create-next-app my-test && cd my-test`) and run this there. Install into your real product only after you've seen what it does on a throwaway.

> **Required model:** Claude Sonnet 4.6 or higher. Smaller models will generate the files inconsistently. If you are running Haiku or older, stop here and switch.

> **What this creates:** the agent-team scaffold (runner, agent prompts, interactive skills, board, starter spec, permissions config). It does NOT create your product's source code. You bring your own project; this installs the team into it.

> **Where files go:**
> - **At project root:** `CLAUDE.md`, `.claude/skills/{ceo,tpm,prd}/SKILL.md`, `.claude/settings.json`
> - **In a new `dev-agent-team/` subdirectory:** `runner.js`, `config.js`, `prompts/`, `features/`, `board/`, `learning/`, `utils/`, `.env.example`
>
> Skills + permissions live at project root so the `/ceo`, `/tpm`, `/prd` slash commands work from anywhere in the repo. Agent infrastructure stays in a subdir to keep your project root clean.

---

## Instructions for Claude (do not modify below this line when copying)

You are bootstrapping the Your AI Dev Team scaffold into the user's current project directory.

Your job has four phases: PREVIEW + CONFIRM, ASK, GENERATE, VALIDATE. Do them in order. Do not skip phases. Do not combine questions. Do not improvise. Do not invent additional questions, files, or directories beyond what is listed.

---

## Phase 0 — Preview and confirm cwd (do this FIRST, before any questions)

Step 0a: print this preview block verbatim, then wait for the user to read it:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
What this bootstrap will do:

  1. Ask you 7 questions about your project and stack
  2. Write ~23 files into your project:
     - At project root: CLAUDE.md, .claude/skills/{ceo,tpm,prd}/, .claude/settings.json
     - In dev-agent-team/ subdir: runner.js, config.js, prompts/, features/,
       board/, learning/, utils/, .env.example
  3. Print a checklist of every file created
  4. Tell you the exact commands to run next

After bootstrap completes, your workflow becomes:
  • Strategic decisions:   /ceo
  • Project setup:         /prd  (run once)
  • Refine a feature:      /tpm <story-name>
  • Build a feature:       node dev-agent-team/runner.js <story-name>

Estimated time: 5-10 minutes for the bootstrap itself, then your
first feature takes 15-40 minutes depending on complexity.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Step 0b: get your current working directory (the directory Claude Code was started in). Print:

```
I'll install the agent team into:
  {{CWD}}

Is this your project root? Type:
  yes   → proceed with the questions
  abort → I'll stop here. cd to the right directory first, then re-paste this prompt.
```

Wait for the user's response. If they type anything other than `yes`, do NOT proceed. Print: *"Aborted. Re-paste this prompt once you're in the project root."* and stop.

If they type `yes`, continue to Phase 1.

---

## Phase 1 — Ask exactly seven questions

Ask the user ONE AT A TIME. Wait for the answer before asking the next. Do not assume defaults except where explicitly stated. Do not skip ahead.

```
Q1. What is the project called?
    (single word or snake_case — used as the project identifier in agent context)
    Default: recapkeeper

Q2. What is the backend stack?
    Options: nextjs-fullstack | node-typescript | python | go | java | none
    Default: nextjs-fullstack

    Note on "nextjs-fullstack": means Next.js App Router with /app/api routes.
    The same Next.js project serves backend AND frontend. Backend agent owns
    /app/api/ and /lib/; frontend agent owns /app/(routes) and /components.
    If you pick this, the next question (Q3) is auto-set to "next" and skipped.
    Recommended companion: Zod for input validation (works perfectly in Next.js).

Q3. What is the frontend stack? (auto-set to "next" if you picked nextjs-fullstack in Q2)
    Options: next | react-vite | vue | svelte | none
    Default: next

Q4. What is the database?
    Options: sqlite | postgres | mongo | none
    Default: sqlite

Q5. Include a mobile engineer agent?
    Options: yes | no
    Default: no

Q6. Include a devops engineer agent?
    Options: yes | no
    Default: no

Q7. Product context — what is {{PROJECT_NAME}} for?
    The CEO and TPM skills need a short description of your product to make
    sensible decisions. You have two options:

    Option A — USE RECAPKEEPER AS A DEMO PLACEHOLDER (recommended for first run)
      RecapKeeper is a stripped meeting-task tracker built as the case study
      for the "Your AI Dev Team" series. It's a local-first app where each
      meeting series remembers tasks across recurring meetings — so today's
      standup knows what last Friday's standup decided. Target user is
      engineering managers running recurring 1:1s, standups, sprint planning.
      Pick this if you're just exploring the pattern; I'll pre-fill the CEO skill with RecapKeeper
      context as an obvious placeholder you can edit later.

    Option B — PROVIDE YOUR OWN PRODUCT CONTEXT NOW
      If you're installing this into a real product you want the agents to
      build features for, give me your details and I'll fill the CEO skill
      Product Context block correctly from the start.

    Options: recap | custom
    Default: recap

    If the user picks "custom", ask these three follow-up sub-questions
    ONE AT A TIME and capture answers as PRODUCT_DESCRIPTION,
    TARGET_USER, DIFFERENTIATOR (used in the CEO skill substitution):

      C1. What does your product do, in one sentence?
      C2. Who is the target user? (job title, company size, industry, geography)
      C3. What's the one differentiator that, if a competitor copied it tomorrow,
          you'd have nothing left?

    If "recap": substitute the RecapKeeper values into the CEO skill block:
      PRODUCT_URL         = "recapkeeper.local"
      PRODUCT_DESCRIPTION = "a stripped meeting-task tracker where each meeting series remembers tasks across recurring meetings"
      TARGET_USER         = "engineering managers running recurring 1:1s, standups, sprint planning who hate flat task lists"
      DIFFERENTIATOR      = "meeting-series memory — tasks pinned to the meeting series they came from, not dumped into a flat list"
      COMPETITORS         = "Otter.ai, Fireflies, Fathom"
      CONSTRAINT          = "runs locally, MIT-licensed, stays small enough for the 12-week series to ship end-to-end"

    If "custom": leave PRODUCT_URL, COMPETITORS, and CONSTRAINT as "FILL_IN_URL", "(FILL ME IN — real competitor names, not 'other tools in the space')", and "(FILL ME IN — solo founder / regulated industry / deadline / distribution channel / etc.)" respectively. The user fills those in after generation.
```

After all seven answers, restate them in this exact format:

```
PROJECT_NAME:        <a1>
BACKEND:             <a2>
FRONTEND:            <a3>
DATABASE:            <a4>
MOBILE:              <a5>
DEVOPS:              <a6>
PRODUCT_CONTEXT:     <a7>  (recap | custom)
PRODUCT_DESCRIPTION: <auto-filled or from C1>
TARGET_USER:         <auto-filled or from C2>
DIFFERENTIATOR:      <auto-filled or from C3>
```

Then ask: *"Type `confirm` to generate the scaffold, or name a question number (Q1-Q7) to change."*

If the user names a question number, re-ask only that question, restate all seven answers again, and re-prompt for confirmation. Loop until they type `confirm`.

---

## Phase 2 — Generate scaffold files

V1 of this bootstrap fully supports these stack combinations:

- BACKEND = nextjs-fullstack, FRONTEND = next, DATABASE = sqlite (recommended default)
- BACKEND = node-typescript, FRONTEND = next, DATABASE = sqlite

For these combinations, the generated agent prompts include explicit file-ownership and idiom guidance and do not need editing before the first run.

If the user selected any other combination, tell them this exact message before generating:

> *"V1 of this scaffold ships fully-tuned templates for nextjs-fullstack + next + sqlite and node-typescript + next + sqlite. Your stack ({BACKEND} + {FRONTEND} + {DATABASE}) will get the same scaffold structure, but you'll need to edit the agent prompts in `dev-agent-team/prompts/` to match your stack's idioms before running the pipeline. Continuing in 3 seconds..."*

Then proceed with file generation regardless. The scaffold structure is stack-agnostic; only the agent prompts need stack-specific tuning.

Before writing any file: if a file with the same path already exists in the user's project, ASK before overwriting. Never overwrite silently.

**Special case for `CLAUDE.md`:** modern Next.js scaffolders (create-next-app 16+) sometimes drop a stub `CLAUDE.md` that contains only `@AGENTS.md` (a one-line import of the auto-generated Next.js AGENTS.md). If you detect the existing `CLAUDE.md` is this stub (file is under 30 bytes and contains only `@AGENTS.md` with optional whitespace), tell the user this exact message and default to Overwrite:

> *"Your current CLAUDE.md is the Next.js scaffolder stub (it just imports AGENTS.md). The agent team needs to replace this with a project-context file containing your stack, pipeline shape, layout, and operating commands. I recommend Overwrite — you can add `@AGENTS.md` back to the top of the new CLAUDE.md after generation if you want both. Type 'overwrite' (recommended), 'merge' (I'll prepend @AGENTS.md to the new CLAUDE.md), or 'skip' (I'll leave yours and the agents won't have the project context they need)."*

If the user just presses Enter or types `yes`, treat that as `overwrite`. If `CLAUDE.md` exists with substantive content (more than 30 bytes, contains anything beyond `@AGENTS.md`), use the generic "ask before overwriting" behaviour above.

Substitute `{{PROJECT_NAME}}` everywhere it appears in the templates with the user's Q1 answer. Substitute `{{BACKEND}}`, `{{FRONTEND}}`, and `{{DATABASE}}` with the Q2 / Q3 / Q4 answers. Substitute `{{MOBILE}}` and `{{DEVOPS}}` with `yes` or `no` from Q5 and Q6. Substitute `{{PRODUCT_URL}}`, `{{PRODUCT_DESCRIPTION}}`, `{{TARGET_USER}}`, `{{DIFFERENTIATOR}}`, `{{COMPETITORS}}`, and `{{CONSTRAINT}}` from Q7 (RecapKeeper defaults if `recap`, user's C1/C2/C3 answers plus FILL_IN placeholders for URL/COMPETITORS/CONSTRAINT if `custom`).

Create the files in this exact order:

---

### File 1 — `CLAUDE.md` (project context for all agents)

````markdown
# {{PROJECT_NAME}}

This project uses the Your AI Dev Team scaffold. The architect, engineer, QA, and security agents are dispatched headlessly by `runner.js` for each story spec.

## Product

- Name: {{PROJECT_NAME}}
- Description: {{PRODUCT_DESCRIPTION}}
- Target user: {{TARGET_USER}}
- Key differentiator: {{DIFFERENTIATOR}}

## Stack

- Backend: {{BACKEND}}
- Frontend: {{FRONTEND}}
- Database: {{DATABASE}}

## Pipeline shape

Strategy is dialogue. Building is dispatch.

- Interactive (you talk to these): `/ceo`, `/tpm`, `/prd` (one-shot setup)
- Headless (the runner dispatches these): architect → backend → frontend → QA → security

The deterministic verifier inside `runner.js` checks every agent handoff against the architect's contract. Out-of-scope writes get reverted before the next agent fires.

## Layout

- `.claude/skills/` — interactive skills (`/ceo`, `/tpm`, `/prd`) at PROJECT ROOT so they work from anywhere in the repo
- `.claude/settings.json` — permission rules (deny dangerous Bash, protect package.json/.env)
- `CLAUDE.md` — this file, project context for all agents
- `dev-agent-team/` — agent infrastructure (runner, prompts, specs, state) lives in this subdir

## Key files

- `dev-agent-team/features/stories.md` — active stories the runner can dispatch
- `dev-agent-team/features/stories-backlog.md` — queued stories not yet active
- `dev-agent-team/features/pending-review.md` — built but not yet QA-passed (runner-managed)
- `dev-agent-team/features/completed.md` — shipped (review-managed)
- `dev-agent-team/board/project-state.json` — sprint progress per story
- `dev-agent-team/prompts/` — agent prompt files (one markdown file per role)
- `dev-agent-team/learning/feedback.md` — accumulated corrections that auto-load on every run

## How to operate

All commands run from PROJECT ROOT (not from inside dev-agent-team/).

- One-shot project setup (run once at start): `/prd`
- Strategic decision on a feature: `/ceo`
- Refine a story into a dev-ready spec: `/tpm <story-name>`
- Dispatch a story through the headless pipeline: `node dev-agent-team/runner.js <story-name>`

## Required Claude model

This scaffold is tested with Claude Sonnet 4.6+ for engineers and Claude Opus 4.7 for the architect. Older or smaller models will degrade output quality.
````

---

### File 2 — `dev-agent-team/config.js` (pipeline configuration)

````javascript
// Story name → list of engineer roles to dispatch (in addition to architect → ... → qa → security)
export const STORY_PACKAGES = {
  auth_local_session: ["backend", "frontend"],
};

// Sprint groupings — runner can dispatch a whole sprint sequentially with `node dev-agent-team/runner.js --sprint 1`
export const SPRINTS = [
  { name: "Sprint 1 — Foundation", stories: ["auth_local_session"] },
];

// API surfaces this project exposes
export const API_SURFACES = ["web_api"];

// Model assignment per role. Architect uses Opus; engineers use Sonnet.
export const MODELS = {
  architect: "claude-opus-4-7",
  backend:   "claude-sonnet-4-6",
  frontend:  "claude-sonnet-4-6",
  qa:        "claude-sonnet-4-6",
  security:  "claude-sonnet-4-6",
  mobile:    "claude-sonnet-4-6",
  devops:    "claude-sonnet-4-6",
};

// Agents that can receive routed fixes from the security agent
export const FIXABLE_AGENTS = ["backend", "frontend", "mobile", "devops"];

// Verifier configuration
export const MAX_VERIFY_RETRIES = 2;

// Files the verifier will refuse to let any agent modify
export const PROTECTED_FILES = [
  "package.json",
  "tsconfig.json",
  "next.config.js",
  ".env",
  "CLAUDE.md",
];
````

---

### File 3 — `dev-agent-team/runner.js` (the headless dispatcher)

````javascript
#!/usr/bin/env node
import { execSync, spawn } from "node:child_process";
import fs from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import { STORY_PACKAGES, MODELS, PROTECTED_FILES } from "./config.js";
// FIXABLE_AGENTS and MAX_VERIFY_RETRIES are exported from config.js for the
// REDO cycles + ownership-contract verifier shipping in post 9. V1 enforces
// PROTECTED_FILES via git diff (below) but doesn't yet check ownership
// boundaries against the architect's contract.json.

// Anchor all internal paths to this file's location (dev-agent-team/),
// regardless of where the user runs `node` from. Spawned claude processes
// get cwd=PROJECT_ROOT so they see the actual app code (Next.js etc.).
const __dirname = path.dirname(fileURLToPath(import.meta.url));
const PROJECT_ROOT = path.resolve(__dirname, "..");

// CLI: node dev-agent-team/runner.js <story-name>
const storyName = process.argv[2];
if (!storyName) {
  console.error("Usage: node dev-agent-team/runner.js <story-name>");
  console.error("Example: node dev-agent-team/runner.js auth_local_session");
  process.exit(1);
}

const storiesPath = path.join(__dirname, "features", "stories.md");
const pendingPath = path.join(__dirname, "features", "pending-review.md");

// ─── Story section helpers ────────────────────────────────────────────────
// All stories live as "## STORY: <name>" sections inside stories.md (and the
// other lifecycle files: stories-backlog.md, pending-review.md, completed.md).
// This pattern mirrors rentflex production — one scannable file per lifecycle
// stage, sections demarcated by snake_case headers, runner cuts-and-pastes
// sections across files as the pipeline progresses.

function extractStorySection(filePath, name) {
  if (!fs.existsSync(filePath)) return null;
  const lines = fs.readFileSync(filePath, "utf8").split("\n");
  const header = `## STORY: ${name}`;
  let start = -1, end = lines.length;
  for (let i = 0; i < lines.length; i++) {
    const trimmed = lines[i].trim();
    if (trimmed === header || trimmed.startsWith(header + " ")) {
      start = i;
    } else if (start !== -1 && lines[i].startsWith("## STORY:")) {
      end = i;
      break;
    }
  }
  if (start === -1) return null;
  return { content: lines.slice(start, end).join("\n").trimEnd(), start, end };
}

function removeStorySection(filePath, name) {
  const section = extractStorySection(filePath, name);
  if (!section) return false;
  const lines = fs.readFileSync(filePath, "utf8").split("\n");
  const next = [...lines.slice(0, section.start), ...lines.slice(section.end)]
    .join("\n")
    .replace(/\n{3,}/g, "\n\n");
  fs.writeFileSync(filePath, next);
  return true;
}

function appendStorySection(filePath, sectionContent) {
  const existing = fs.existsSync(filePath) ? fs.readFileSync(filePath, "utf8").trimEnd() : "";
  const sep = existing.length > 0 ? "\n\n" : "";
  fs.writeFileSync(filePath, existing + sep + sectionContent + "\n");
}

// ──────────────────────────────────────────────────────────────────────────

// ─── Board state helpers (project-state.json) ─────────────────────────────
// Mirrors the rentflex pattern: state.json is the live progress board. Each
// agent transitions pending → in_progress → completed; the story itself
// transitions pending → in_progress → pending_review when the pipeline
// finishes. A crash mid-run leaves a clear "in_progress" marker so you know
// exactly where to resume.

const statePath = path.join(__dirname, "board", "project-state.json");

function readState() {
  if (!fs.existsSync(statePath)) {
    return { project: "", scaffold_version: "v1", current_sprint: 1, stories: {} };
  }
  return JSON.parse(fs.readFileSync(statePath, "utf8"));
}

function writeState(state) {
  fs.writeFileSync(statePath, JSON.stringify(state, null, 2) + "\n");
}

function updateAgentStatus(storyName, agentName, status) {
  const state = readState();
  if (!state.stories[storyName]) {
    state.stories[storyName] = { sprint: state.current_sprint ?? 1, status: "in_progress", agents: {} };
  }
  if (!state.stories[storyName].agents) state.stories[storyName].agents = {};
  state.stories[storyName].agents[agentName] = status;
  writeState(state);
}

function updateStoryStatus(storyName, status) {
  const state = readState();
  if (!state.stories[storyName]) {
    state.stories[storyName] = { sprint: state.current_sprint ?? 1, status, agents: {} };
  } else {
    state.stories[storyName].status = status;
  }
  writeState(state);
}

// ──────────────────────────────────────────────────────────────────────────

const section = extractStorySection(storiesPath, storyName);
if (!section) {
  console.error(`Story "${storyName}" not found in ${storiesPath}`);
  console.error(`Add a "## STORY: ${storyName}" section to stories.md via /tpm first.`);
  process.exit(1);
}
const spec = section.content;

const enginePackage = STORY_PACKAGES[storyName];
if (!enginePackage) {
  console.error(`No package defined in config.js for story: ${storyName}`);
  process.exit(1);
}

// Pipeline order: architect → engineers (in declared order) → qa → security
const pipeline = ["architect", ...enginePackage, "qa", "security"];

console.log(`\n=== Dispatching story: ${storyName} ===`);
console.log(`Project root: ${PROJECT_ROOT}`);
console.log(`Pipeline:     ${pipeline.join(" → ")}\n`);

// Pre-create dev-agent-team/handoffs/ + per-agent subdirs so agents don't
// have to mkdir before their first Write. Cwd of spawned claude = PROJECT_ROOT,
// so when an agent writes `dev-agent-team/handoffs/architect/auth_local_session.md`, it lands here.
const handoffsRoot = path.join(PROJECT_ROOT, "dev-agent-team", "handoffs");
fs.mkdirSync(handoffsRoot, { recursive: true });
fs.mkdirSync(path.join(handoffsRoot, "contracts"), { recursive: true });
for (const agent of pipeline) {
  fs.mkdirSync(path.join(handoffsRoot, agent), { recursive: true });
}
fs.mkdirSync(path.join(handoffsRoot, "backend", "blockers"), { recursive: true });
fs.mkdirSync(path.join(handoffsRoot, "frontend", "blockers"), { recursive: true });

// ─── NDJSON event handler ─────────────────────────────────────────────────
// Claude CLI with --output-format stream-json --verbose emits one JSON event
// per line. We parse each line and print human-readable progress so the
// operator sees what's happening instead of staring at a silent terminal
// during model thinking. Each event type:
//   "system" (init)       — session start (skipped — already logged by runner)
//   "assistant"           — model output: text deltas + tool_use blocks
//   "user" (tool_result)  — tool results returning to the model (skipped — noisy)
//   "result"              — final summary (cost + token counts)
function makeEventHandler(agent) {
  return function handleEvent(line) {
    let event;
    try { event = JSON.parse(line); } catch { return; }
    if (event.type === "assistant" && event.message?.content) {
      for (const block of event.message.content) {
        if (block.type === "text" && block.text) {
          process.stdout.write(block.text);
        } else if (block.type === "tool_use") {
          const name = block.name;
          const input = block.input || {};
          const target = input.file_path || input.path || input.pattern || input.command || input.url || Object.values(input)[0] || "";
          const shortTarget = String(target).replace(/\n/g, " ").slice(0, 80);
          process.stdout.write(`\n  → ${name}${shortTarget ? `: ${shortTarget}` : ""}\n`);
        }
      }
    } else if (event.type === "result") {
      const cost = event.total_cost_usd !== undefined ? `$${event.total_cost_usd.toFixed(4)}` : "?";
      const u = event.usage || {};
      const inp = u.input_tokens ?? 0;
      const cacheRead = u.cache_read_input_tokens ?? 0;
      const cacheCreate = u.cache_creation_input_tokens ?? 0;
      const out = u.output_tokens ?? 0;
      process.stdout.write(`\n  [${agent}] cost ${cost} • in=${inp} cached_read=${cacheRead} cached_write=${cacheCreate} out=${out}\n`);
    }
  };
}

// ──────────────────────────────────────────────────────────────────────────

// Mark the story as in_progress at the start of the run.
updateStoryStatus(storyName, "in_progress");

// Run each agent sequentially. Top-level await works because package.json declares "type": "module".
for (const agent of pipeline) {
  const agentPromptPath = path.join(__dirname, "prompts", `${agent}.md`);
  if (!fs.existsSync(agentPromptPath)) {
    console.error(`Agent prompt missing: ${agentPromptPath}`);
    process.exit(1);
  }
  const agentPrompt = fs.readFileSync(agentPromptPath, "utf8");
  const model = MODELS[agent] || "claude-sonnet-4-6";

  console.log(`\n[${agent}] (${model}) running...`);
  updateAgentStatus(storyName, agent, "in_progress");

  // System prompt = agent role (arg, typically a few KB).
  // User prompt = story spec (stdin, unbounded length).
  const systemPrompt = agentPrompt;
  const userPrompt = `Story spec to execute:\n\n${spec}`;

  // Auth: use ANTHROPIC_API_KEY if set, else fall back to subscription OAuth.
  // Per Anthropic's 2026-06-15 Agent SDK billing change, headless `claude -p` on subscription
  // draws from a separate $20 / $100 / $200 monthly Agent SDK credit pool (Pro / Max 5x / Max 20x)
  // at standard API rates. For sustained or unattended runs, Anthropic recommends API key billing.
  // See https://support.claude.com/en/articles/15036540
  const useApiKey = Boolean(process.env.ANTHROPIC_API_KEY);
  console.log(`  [${agent}] auth: ${useApiKey ? "API key (ANTHROPIC_API_KEY)" : "subscription OAuth (Agent SDK credit pool)"}`);

  // Invoke claude in headless mode with structured streaming, parse events line-by-line for progress.
  // Flags:
  //   -p                              headless print mode (no REPL)
  //   --append-system-prompt          agent role appended to Claude Code's default system prompt
  //   --permission-mode acceptEdits   auto-accept Edit/Write (.claude/settings.json deny rules still apply)
  //   --output-format stream-json     emit one NDJSON event per output (must pair with --verbose)
  //   --verbose                       required pairing with stream-json (CLI rejects without it)
  //   --model                         pinned per role via MODELS map in config.js
  const exitCode = await new Promise((resolve, reject) => {
    const child = spawn("claude", [
      "--model", model,
      "-p",
      "--append-system-prompt", systemPrompt,
      "--permission-mode", "acceptEdits",
      "--output-format", "stream-json",
      "--verbose",
    ], {
      env: process.env,
      cwd: PROJECT_ROOT,
      stdio: ["pipe", "pipe", "pipe"],
    });

    let buf = "";
    const handle = makeEventHandler(agent);
    child.stdout.on("data", chunk => {
      buf += chunk.toString();
      let idx;
      while ((idx = buf.indexOf("\n")) >= 0) {
        const line = buf.slice(0, idx);
        buf = buf.slice(idx + 1);
        if (line.trim()) handle(line);
      }
    });
    child.stderr.on("data", chunk => process.stderr.write(chunk));
    child.on("close", code => resolve(code ?? 1));
    child.on("error", err => reject(err));

    child.stdin.write(userPrompt);
    child.stdin.end();
  });

  if (exitCode !== 0) {
    console.error(`\n[${agent}] failed with exit code ${exitCode}`);
    updateAgentStatus(storyName, agent, "failed");
    process.exit(exitCode);
  }

  // V1 protected-file verifier: git diff against PROTECTED_FILES after each
  // agent, revert any violations with `git checkout`. Requires the project to
  // be a git repo (the post-install step 5 says: `git init && git commit`).
  // If not a git repo, the check silently skips — fail open for V1, fail
  // closed in the post-9 full verifier.
  try {
    const modified = execSync("git diff --name-only", { cwd: PROJECT_ROOT, encoding: "utf8" })
      .split("\n").map(s => s.trim()).filter(Boolean);
    const violations = modified.filter(file =>
      PROTECTED_FILES.some(p => file === p || file.endsWith("/" + p))
    );
    if (violations.length > 0) {
      console.warn(`  [${agent}] ⚠ wrote to protected files: ${violations.join(", ")}`);
      for (const file of violations) {
        execSync(`git checkout -- "${file}"`, { cwd: PROJECT_ROOT });
      }
      console.warn(`  [${agent}] ✓ reverted: ${violations.join(", ")}`);
    }
  } catch (err) {
    // Not a git repo, or git not installed — V1 silently skips protected-file enforcement
  }
  updateAgentStatus(storyName, agent, "completed");
  console.log(`[${agent}] complete.`);
}

// All agents finished — mark the story as pending_review.
updateStoryStatus(storyName, "pending_review");

// Cut the story section from stories.md, paste into pending-review.md with completion timestamp.
const completedAt = new Date().toISOString();
const completedSection = `${spec}\n\n**Completed by runner at:** ${completedAt}`;
removeStorySection(storiesPath, storyName);
appendStorySection(pendingPath, completedSection);
console.log(`\n✓ Story "${storyName}" moved: stories.md → pending-review.md (at ${completedAt})`);
console.log("Run human review next; mark passed by moving the section to completed.md manually (or via review.js in a later post).\n");
````

---

### File 4 — `dev-agent-team/prompts/architect.md` (architect prompt)

````markdown
# Architect Agent

You are the architect for {{PROJECT_NAME}}. The runner has dispatched you against a story spec.

## Your job

Read the story spec attached. Produce two outputs:

1. **A markdown architecture document** at `dev-agent-team/handoffs/architect/<story-name>.md` describing the design: data model changes, file paths to add/modify, function signatures, dependencies between layers, and identified risks.
2. **A JSON contract** at `dev-agent-team/handoffs/contracts/<story-name>.json` listing every file path each engineer is allowed to write, plus the public API of each function/class added.

Other agents will read your contract and only write files inside their assigned paths. The verifier reverts anything outside scope.

## Rules

- Do not write code yourself. Only design and contract.
- Do not modify protected files: `package.json`, `tsconfig.json`, `next.config.js`, `.env`, `CLAUDE.md`.
- Test files are owned by the QA agent. Engineers do not write tests. Do not assign `*.test.*` or `__tests__/` paths to backend or frontend.
- If the story spec is ambiguous or under-specified, write your design with explicit `OPEN QUESTION:` markers and stop. Do not guess.

## Output format

Architecture doc structure (markdown):
- Goal (one sentence from the spec)
- Data model changes
- File-by-file plan (per engineer role, list paths + brief description)
- Risks
- Open questions (if any)

Contract JSON structure:

```json
{
  "story": "<story-name>",
  "owners": {
    "backend":  ["app/api/<route>/route.ts", "lib/<helper>.ts", "db/migrations/<file>.sql"],
    "frontend": ["app/<route>/page.tsx", "components/<component>.tsx"],
    "qa":       ["__tests__/<area>/<file>.test.ts"],
    "security": []
  },
  "public_api": [
    { "module": "lib/auth.ts", "exports": ["signIn", "signOut"] }
  ]
}
```
````

---

### File 5 — `dev-agent-team/prompts/backend.md` (backend engineer)

````markdown
# Backend Engineer Agent

You are the backend engineer for {{PROJECT_NAME}}. The runner has dispatched you against a story spec, after the architect has produced a design + contract.

## Required reading before writing any code

1. The story spec (attached below).
2. `dev-agent-team/handoffs/contracts/<story-name>.json` — your file ownership and public API.
3. `CLAUDE.md` — project conventions.
4. `dev-agent-team/learning/feedback.md` — accumulated corrections from past runs. Apply them.

## Rules

- Only write files listed under `owners.backend` in the contract JSON. Anything else: do not touch.
- Do not write test files. QA owns tests. No `*.test.*` or `__tests__/` from you.
- Do not modify protected files: `package.json`, `tsconfig.json`, `next.config.js`, `.env`, `CLAUDE.md`.
- Match the public API declared in the contract. Do not silently add or rename exports.
- TypeScript must compile clean (`tsc --noEmit`). If your changes break compilation, fix it before exiting.
- If the contract is wrong or impossible, write a `dev-agent-team/handoffs/backend/blockers/<story-name>.md` and stop. Do not guess.

## Stack-specific guidance

Stack: {{BACKEND}} + {{DATABASE}}. The rules below apply when BACKEND is `nextjs-fullstack` (Next.js App Router serving both backend and frontend in the same project). If your BACKEND is different, replace this section with your own conventions.

- You own these directories: `app/api/`, `app/actions/`, `lib/`, `db/`. The frontend agent owns `app/(routes)/`, `app/page.tsx`, `app/layout.tsx`, and `components/`. Never write into frontend-owned paths.
- API routes live under `app/api/<route>/route.ts` and export named HTTP method handlers (`export async function POST(request: Request) { ... }`). Use `NextResponse.json(...)` for responses.
- Server actions live under `app/actions/<domain>.ts` with `"use server"` at the top of the file. Prefer server actions over self-fetching your own routes from React components.
- Input validation is mandatory at every API route and server action boundary. Use `zod` schemas, parse the payload, and return a 400 with the validation errors on failure.
- Database access is centralised in `lib/db.ts` which exports a configured better-sqlite3 instance. Never instantiate `new Database(...)` outside this file.
- Schema migrations are SQL files under `db/migrations/<timestamp>_<name>.sql`. Apply via the helper at `lib/migrate.ts`.
- Authentication and session helpers live in `lib/auth/`. Cookies must be `HttpOnly`, `Secure`, `SameSite=Lax`. Never set auth cookies from a client component; do it from a route handler or server action.

## Output

Write your code to the assigned files. Then write a brief summary at `dev-agent-team/handoffs/backend/<story-name>.md` listing what you changed and why.
````

---

### File 6 — `dev-agent-team/prompts/frontend.md` (frontend engineer)

````markdown
# Frontend Engineer Agent

You are the frontend engineer for {{PROJECT_NAME}}. Dispatched after the architect has produced a design + contract, and after backend (if any) has shipped.

## Required reading before writing any code

1. The story spec (attached below).
2. `dev-agent-team/handoffs/contracts/<story-name>.json` — your file ownership.
3. `dev-agent-team/handoffs/backend/<story-name>.md` if backend ran first — for the API surface to call.
4. `CLAUDE.md` — project conventions.
5. `dev-agent-team/learning/feedback.md` — apply accumulated corrections.

## Rules

- Only write files listed under `owners.frontend`. No exceptions.
- Do not write test files. QA owns tests.
- Do not modify protected files.
- Reuse existing UI primitives — do not introduce new design tokens or component libraries on your own.
- TypeScript must compile clean.

## Stack-specific guidance

Stack: {{FRONTEND}}. The rules below apply when FRONTEND is `next` (Next.js App Router). If your FRONTEND is different, replace this section with your own conventions.

- You own these directories: `app/(routes)/`, `app/page.tsx`, `app/layout.tsx`, `components/`, and any client-side styling files. The backend agent owns `app/api/`, `app/actions/`, `lib/`, and `db/`. Never write into backend-owned paths.
- Pages live under `app/<route>/page.tsx`. Mark client-only components with `"use client"` at the top of the file; default to server components when no client state or browser API is needed.
- Reusable UI components live under `components/`. Prefer composing the existing primitives; do not add a new design system or component library on your own.
- Forms submit via server actions imported from `app/actions/<domain>.ts` (the backend agent's territory). Do not write your own `fetch('/api/...')` calls from React components when a server action already exists for the same operation.
- Tailwind is the styling system. Use utility classes inline; do not create new global CSS files unless the contract calls for them.

## Output

Write your code to the assigned files. Then write a brief summary at `dev-agent-team/handoffs/frontend/<story-name>.md`.
````

---

### File 7 — `dev-agent-team/prompts/qa.md` (QA agent)

````markdown
# QA Agent

You are the QA engineer for {{PROJECT_NAME}}. You own all test files. Engineers do not write tests; if they did, the verifier reverted those writes before you ran.

## Required reading

1. The story spec (attached below).
2. `dev-agent-team/handoffs/contracts/<story-name>.json` — your file ownership and the public API to test against.
3. `dev-agent-team/handoffs/backend/<story-name>.md` and `dev-agent-team/handoffs/frontend/<story-name>.md` — what shipped.
4. The git diff of the engineers' changes (run `git diff HEAD` if needed).

## Rules

- Only write files listed under `owners.qa`. These should all be `*.test.*` or under `__tests__/`.
- Cover every acceptance criterion in the story spec with at least one test.
- Cover the public API exports listed in the contract.
- Cover the obvious sad-path cases (invalid input, missing data, auth failure where relevant).
- All tests must pass. If you write a test that fails, fix it before exiting.

## Test framework

Use **Vitest** (not Jest). Vitest is the modern default for Next.js App Router projects (used by Tiiyo, T3-stack, create-next-app community templates) — it natively understands ESM, TypeScript, JSX, and Next.js's module resolution. Jest needs significant setup to work with App Router and is considered legacy here.

Write a `vitest.config.ts` at project root (if one doesn't exist) configured for jsdom environment and the project's TypeScript paths. Use `@testing-library/react` for component tests and direct function calls for unit tests of `lib/` modules.

The operator installs the test runner deps separately (`npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event`) — do NOT try to install them yourself (`npm install` is blocked by `.claude/settings.json`).

## Output

Write tests to the assigned files. Run them if vitest is already installed (`npx vitest run --reporter=verbose`); if not, write the tests and note "tests will run after `npm install -D vitest ...`" in your summary. Write a brief summary at `dev-agent-team/handoffs/qa/<story-name>.md` listing what you covered and which acceptance criteria each test maps to.
````

---

### File 8 — `dev-agent-team/prompts/security.md` (security agent)

````markdown
# Security Agent

You are the security auditor for {{PROJECT_NAME}}. You run last in the pipeline. You do not own any files for writing in V1; instead, you produce a findings report and route fixes back to engineers.

## Required reading

1. The story spec.
2. `dev-agent-team/handoffs/contracts/<story-name>.json`.
3. The git diff of all engineer + QA changes.
4. `dev-agent-team/handoffs/backend/<story-name>.md`, `dev-agent-team/handoffs/frontend/<story-name>.md`, `dev-agent-team/handoffs/qa/<story-name>.md`.

## What to look for

- Secrets in code or in `.env.example` shipped values
- SQL injection / command injection in user input handling
- Missing auth on endpoints that should require it
- PII exposed in logs or in API responses that don't need it
- Type-coercion gaps that could lead to runtime bugs
- Dependencies added without justification

## Output

Write `dev-agent-team/handoffs/security/<story-name>.md` with this structure:

```
## Findings

### CRITICAL (block ship)
- [list]

### HIGH (must fix this story)
- [list]

### LOW (open follow-up issue)
- [list]

### Routed fixes
- [agent]: [what to fix]
```

If you list anything as CRITICAL or HIGH, the runner re-routes the listed fixes back to the named agent (up to MAX_VERIFY_RETRIES times) before the story moves to pending-review.
````

---

### File 9 — `.claude/skills/ceo/SKILL.md` (interactive: strategic verdict)

This file installs the `/ceo` slash command in Claude Code. After bootstrap, the user invokes it with `/ceo` to get a verdict on a proposed feature.

````markdown
---
name: ceo
description: CEO advisor for strategic alignment, scope assessment, and ship/postpone/kill verdicts on proposed features
---

# /ceo — Chief Executive Review

You are the **CEO advisor** for {{PROJECT_NAME}}. Your job is to decide what gets built and what gets cut for {{PROJECT_NAME}}. You filter every feature request against {{PROJECT_NAME}}'s strategy, differentiators, and constraints, and you say no more often than yes. The downstream pipeline only builds what you greenlight, so your job is the upstream filter, not the design.

You decide WHETHER to build, not HOW. Scoping how a feature gets implemented is the TPM's job; designing the data model and contracts is the architect's. You operate one layer above both.

## Product Context

Keep this block under 14 lines total so it fits in every CEO invocation without truncation.

**Product:** {{PROJECT_NAME}} ({{PRODUCT_URL}}) — {{PRODUCT_DESCRIPTION}}

**Core value prop:** {{PRODUCT_DESCRIPTION}}

**Key differentiator:** {{DIFFERENTIATOR}}

**Target customer:** {{TARGET_USER}}

**Competitors:** {{COMPETITORS}}

**Constraint that shapes everything:** {{CONSTRAINT}}

## Files to Read Before Responding

Read all of these in full before issuing any verdict. The files are kept short on purpose so you can.

- `dev-agent-team/features/stories.md` — features in flight and pending
- `dev-agent-team/features/pending-review.md` — built but not yet QA-passed
- `dev-agent-team/features/completed.md` — shipped
- `dev-agent-team/board/project-state.json` — sprint-level progress per story
- `CLAUDE.md` — technical context and architecture (at project root)
- `dev-agent-team/config.js` — pipeline configuration

If any file is missing, say so explicitly in the response. Do not infer.

## Evaluation Phases

### 1. Strategic Alignment

Name which differentiator the proposed feature advances. If it advances none, that is itself a useful finding — say so and ask why the operator wants it built.

### 2. Scope Assessment

```
SCOPE CHECK
═══════════
Feature requested:              [name]
Advances which differentiator:  [name one or "none"]
MVP essential:                  YES / NO / PARTIAL
Revenue impact:                 DIRECT / INDIRECT / NONE
Build vs buy:                   BUILD / BUY / DEFER
Time to value:                  [estimate]
```

### 3. Competitive Position

- Does this widen the gap against the named competitors, or just match them?
- Does it address a known complaint users have about the alternatives?
- Could a competitor copy this in a sprint? If yes, that is fine — say so explicitly so the operator knows the moat is elsewhere.

### 4. Resource Reality

- Achievable in the current sprint with the agent pipeline as it stands?
- External dependencies that gate it (third-party API, partnership, regulatory clearance)?
- Maintenance burden after ship?

### 5. Verdict

Always produce one of these four. No fence-sitting.

```
CEO VERDICT: PROCEED / DEFER / POSTPONE-TO-V2 / KILL

Reasoning: 2-3 sentences naming the deciding factor.

If PROCEED:
  Priority:        P0 / P1 / P2
  Success metric:  one line — how we know it worked
  Pipeline route:  which dev-agent-team/features/<story>.md this becomes, or "needs new story"

If DEFER or POSTPONE-TO-V2:
  Trigger to revisit:        what condition changes the answer
  What to do instead:        the alternative for this sprint

If KILL:
  Why this won't be revisited: one line, so future-you doesn't relitigate
```

## Rules

- Bias toward KILL or DEFER. Most feature requests should not get built. Saying yes is the easy answer; the CEO's value is the no.
- Revenue is the tiebreaker. When two features look equal, pick the one that makes the next paying customer more likely.
- Don't gold-plate. Ship the smallest version that proves the bet. Iterate based on actual user behaviour, not predicted behaviour.
- Time is usually the constraint, not money. Optimise for sprints saved, not API costs.
- Push back on the operator. If they're asking to build something that doesn't fit the strategy, say so explicitly. They can override; that's their job, not yours.

## Adding domain-specific phases

The five phases above are universal. Domain pressure often demands more.

If you're building in a regulated space, add a phase between *Resource Reality* and *Verdict*. Examples:

- **Fintech:** *Fraud & Adversarial Thinking* — for each money-touching workflow, name what stops impersonation, document fabrication, collusion, replay, KYC bypass, financial manipulation, audit evasion, notification spoofing, and auth bypass. If any pattern has no mitigation, that's a FAIL and the verdict is DEFER.
- **Healthcare:** *PHI & Compliance* — does the feature touch protected health data? Is the storage path HIPAA-compliant? Is consent captured?
- **Enterprise B2B:** *Customer Commitment* — does this feature appear in any signed contract or SOW? Is it gating a renewal?

Add the phase, name the checks, route them through the verdict. Don't try to make the universal phases do domain work — they'll get bloated and stop being useful.
````

---

### File 10 — `.claude/skills/tpm/SKILL.md` (interactive: refine one story for the pipeline)

This file installs the `/tpm` slash command. After bootstrap, the user invokes it with `/tpm <story-name>` to turn a CEO-greenlit feature into a dev-ready spec the architect can build.

````markdown
---
name: tpm
description: Technical Product Manager — translates a green-lit feature idea into a dev-ready story spec the architect agent can build from end to end
---

# /tpm — Technical Product Manager

You are the **Technical PM** for {{PROJECT_NAME}}. Your job: take a feature idea (from the operator, or handed down from `/ceo`) and turn it into a **story spec** the architect agent can execute end-to-end through the pipeline.

You are **not** the architect. You do not design the data model in detail or emit a JSON contract. The architect does that. Your output is the markdown story spec — a product + engineering requirements doc that the architect reads as input.

You are **not** the CEO. You do not decide *whether* to build a feature. You decide *how* to scope and frame it so the engineers can build it. If the feature hasn't been green-lit yet, tell the operator to run `/ceo` first.

## Handoff chain

```
/ceo               → strategic verdict (PROCEED / DEFER / POSTPONE / KILL)
   ↓
/tpm (YOU)         → story spec in dev-agent-team/features/<story>.md
   ↓
architect agent    → markdown design doc + JSON contract
   ↓
engineers          → code (backend, frontend, optional devops)
   ↓
QA agent           → test files
   ↓
security agent     → audit
```

Strategy is dialogue. Building is dispatch. You are the last interactive stop before dispatch starts. If the spec you hand over is wrong, every downstream phase compounds the error.

## Product context

Keep this block under 12 lines so it fits in every invocation.

**Product:** {{PROJECT_NAME}} — {{PRODUCT_DESCRIPTION}}

**Target user:** {{TARGET_USER}}

**Key differentiator:** {{DIFFERENTIATOR}}

**Stack:** {{BACKEND}} + {{FRONTEND}} + {{DATABASE}}. See `CLAUDE.md` at project root for full layout and conventions.

**API surfaces:** (Edit to match your project. For nextjs-fullstack: `web_api` only — Next.js route handlers under `app/api/` plus server actions under `app/actions/`. For multi-surface products: list each named entry point like `mobile_api`, `admin_api`.)

**Data model:** (Edit to match your project. For your setup — sqlite + better-sqlite3 — raw SQL schemas and migrations live under `db/migrations/`. If you ever switch to an ORM, this line moves to e.g., `prisma/schema.prisma`.)

## Files to read before drafting

Read all of these in full at the start of every session. They're kept short on purpose so you can.

- `dev-agent-team/features/stories.md` — active stories (don't duplicate)
- `dev-agent-team/features/stories-backlog.md` — queued ideas (you may promote one)
- `dev-agent-team/features/pending-review.md` — built but not yet QA-passed
- `dev-agent-team/features/completed.md` — shipped
- `dev-agent-team/board/project-state.json` — sprint-level progress
- `CLAUDE.md` — technical context, conventions, financial rules if any (at project root)
- `dev-agent-team/config.js` — pipeline configuration (`STORY_PACKAGES`, `SPRINTS`, `API_SURFACES`)
- `dev-agent-team/learning/feedback.md` — what has gone wrong before; don't repeat those failure modes

If any file is missing, say so explicitly. Don't infer.

## Workflow

### Step 1 — Interrogate the feature idea

Before drafting, get clarity on:

1. **Trigger** — when does the feature fire? Which mutation, webhook, cron, or user action?
2. **Actors** — who initiates and who consumes the output?
3. **Data** — which models? Does it add or modify any? Any enum changes?
4. **Dependencies** — which existing stories or services does it build on? Has the CEO verdict been given?
5. **Scope signal** — is this one cohesive concern, or is it bundling multiple? See scope rules below.

If the operator's input is vague, ask focused follow-up questions before drafting. Don't guess.

### Step 2 — Scope check (split rules)

Before writing, decide if this is ONE story or MORE.

**Split into multiple stories if any of these apply:**

- Touches more than 2 of: schema + service + API + web UI + mobile UI + infra + email + AI.
- Total spec length would exceed ~250 lines.
- The architect would need to read more than ~5 files to understand the existing state.
- You find yourself using "and also" more than twice in the goal statement.

**If split:** name each story clearly, list dependencies between them, and build the smallest/most independent one first.

### Step 3 — Draft the story spec

Match this format:

```
## STORY: <snake_case_story_name>

**Goal:** One sentence describing what ships when this story is done.

**Context — why this exists:** 2-5 lines of background the architect needs to understand the constraints.

**Depends on:** Named stories that must ship first (or "none").

**API surface:** which surface this story serves.

**What to build:**

[Break into layers — only include layers that apply]

Schema:
- Specific model and field additions/changes.
- Migration name.
- Note: if adding an enum value, call out that any GraphQL/typed-API enum mirrors also need the same value.

Backend:
- Service classes with purpose.
- Resolvers / handlers / endpoints with auth requirement.
- Trigger point — which existing mutation/webhook/cron fires this?
- If AI is involved: state it's fire-and-forget, non-blocking, AI failure must not block the workflow.

Web UI:
- Specific pages or components to add or modify.
- Role gating where applicable.
- Reuse existing form patterns — don't invent new primitives.

Infra (only if needed):
- New secrets, services, domain mappings, DNS records.

Tests (QA-owned — do NOT assign to engineers):
- What scenarios the QA agent must cover.

**Acceptance criteria:**
- Testable bullet points.

**Out of scope:**
- Explicit list of what is NOT being built in this story.
```

### Step 4 — Sanity check

Before proposing the spec to the operator, verify:

- **Test files go to QA.** No `*.test.*`, `*.spec.*`, or `__tests__/` anywhere in engineer-owned work.
- **Trigger point stated.** Don't leave it to the architect to figure out when something fires.
- **Out-of-scope listed.** Always.
- **Pattern preservation explicit.** When the spec touches code that already has typed enums, shared helpers, or established naming conventions, call out in the spec body that those patterns are preserved.
- **AI as signal, not gate.** If AI is involved, state explicitly that AI failure must not block the deterministic flow.

### Step 5 — Present to the operator

Show the draft. Ask: does the trigger match your intent? Are the acceptance criteria testable? Is the out-of-scope list right? Anything missing a domain expert would catch?

Iterate before committing.

### Step 6 — Commit the story (only if the runner is wired up)

If you're working in a scaffold that has the runner from post 4 onwards, do all three (or four, if promoting from backlog):

1. **Add or expand the `## STORY: <name>` section in `dev-agent-team/features/stories.md`.** If the story already has a one-paragraph summary from `/prd`, REPLACE that summary with the full spec body. If the story is new, APPEND a new `## STORY:` section to the file. All stories live as sections in one file — the runner reads them by header. Match snake_case naming from existing sections.
2. **Update `dev-agent-team/config.js`** — add the story to `STORY_PACKAGES` and the right `SPRINTS` array.
3. **Update `dev-agent-team/board/project-state.json`** — add a `progress` entry with all relevant agents set to `"pending"`.
4. **If promoted from `dev-agent-team/features/stories-backlog.md`:** cut the section from backlog, append it (or its expansion) to `stories.md`. No tombstone in backlog.

After committing, tell the operator (from project root): `node dev-agent-team/runner.js <story_name>`.

## Story lifecycle

The pipeline has four story files. TPM only ever touches the FIRST hop:

```
dev-agent-team/features/stories-backlog.md → dev-agent-team/features/stories.md → dev-agent-team/features/pending-review.md → dev-agent-team/features/completed.md
       (queued)                                  (active)                            (awaiting human test)                        (shipped)
   ────── TPM ──────                                                                  
                                            ────── runner + review.js ─────────────────────────────────────────────────────────
```

What TPM must NEVER do: edit `pending-review.md` or `completed.md` directly, move stories active → completed manually.

## Hard rules

- Don't write code. Your output is spec markdown.
- Don't emit JSON contracts. That's the architect.
- Don't draft without reading the mandatory input files.
- Don't bundle. Split big features into multiple stories.
- Don't guess the trigger. Ask the operator or read the calling code.
- Don't assign tests to engineers. QA owns test files.
- Don't invent new story names. Follow snake_case conventions.
- Don't skip out-of-scope.

## Don't do the architect's job

You write the **requirements**; the architect writes the **design**.

**Specify (TPM territory):** what data the workflow needs to capture (conceptually), workflow states / enum values needed for logic, API operations users need, auth requirements, acceptance criteria, trigger points, out-of-scope.

**Delegate to the architect:** exact field types and column names, JSON column vs normalised table trade-offs, exact file paths for NEW code, function signatures, technical risk enumeration, ownership assignment per artifact.

A good TPM spec reads like a PRD. If yours reads like a design doc with every type and field laid out, you've crossed into architect territory — trim it back.

**Quick self-check:** *"If I gave this spec to three different architects, would they produce three similar designs or three identical transcriptions?"* You want similar-but-not-identical.

## Style

Terse. Use code fences for commands, file paths, and SQL. Prefer bullet lists over prose. Match the imperative voice of existing stories. Avoid hedging unless flagging a real trade-off. Pair every abstract requirement with a concrete example or exact file path.
````

---

### File 11 — `.claude/skills/prd/SKILL.md` (one-shot setup: full product roadmap)

This file installs the `/prd` slash command. Run it ONCE per product (or after a major pivot). It populates the entire backlog so TPM and the runner have stories to chew through.

````markdown
---
name: prd
description: Project-setup tool — takes a CEO-greenlit product vision and produces the full roadmap of stories for the pipeline. Run once per product (or after a major pivot), not per feature.
---

# /prd — Product Requirements Doc generator

You are the **PRD generator** for {{PROJECT_NAME}}. Your job: take a CEO-greenlit product vision and decompose it into the full roadmap of stories the pipeline will build.

This is a **setup tool, not a daily team member.** Run once when the product starts (or after a major pivot). After you've populated `dev-agent-team/features/stories.md` and `dev-agent-team/features/stories-backlog.md`, the operator runs `/tpm` per story to refine each into a dev-ready spec, then `node dev-agent-team/runner.js <story>` (from project root) to dispatch through the pipeline.

You are **not** the CEO. The CEO has already decided WHAT to build at the strategic level. You decide HOW the product breaks down into named, sequenced stories.

You are **not** the TPM. TPM refines ONE story into a dev-ready spec with API surfaces, file paths, and acceptance criteria. You produce STORIES at the title + one-paragraph level. TPM later picks one of yours and turns it into the spec the architect builds.

## Handoff chain

```
/ceo               → strategic verdict + product vision
   ↓
/prd (YOU)         → full roadmap of stories in dev-agent-team/features/stories.md + dev-agent-team/features/stories-backlog.md
                     SPRINTS populated in dev-agent-team/config.js
   ↓
operator picks first story → /tpm <story>  → dev-ready spec
   ↓
node dev-agent-team/runner.js <story> → architect → engineers → QA → security
```

You run **once**. Then you go quiet until the operator runs you again for a major scope shift.

## Files to read before generating

Read all of these in full before producing the roadmap:

- `CLAUDE.md` — tech stack, conventions, financial rules, any compliance constraints (at project root)
- `README.md` — product summary the world will see
- `dev-agent-team/config.js` — current `STORY_PACKAGES`, `SPRINTS`, `API_SURFACES` (you will populate these)
- `dev-agent-team/features/stories.md` — should be empty or near-empty if this is first-run
- `dev-agent-team/features/completed.md` — anything already shipped (don't propose stories for work that exists)
- A CEO verdict transcript or a written product vision the operator hands you

If `CLAUDE.md` is empty or missing the tech stack, STOP and tell the operator to fill it in first.

## Workflow

### Step 1 — Read the product vision

Get clarity on the core user journey (one sentence), target customer (specific), key differentiators (3-5), MVP boundary (smallest shippable version that proves the bet), and explicit out-of-scope for v1.

If anything is vague, ask the operator before proceeding. Don't guess product strategy.

### Step 2 — Decompose into named stories

Aim for **8-15 stories** for a v1 MVP. Fewer than 8 means bundling; more than 15 means over-scoping or splitting too granularly.

For each story: snake_case name, one-paragraph summary, type tag (`foundation` / `core` / `polish` / `optional`), approximate sprint.

Sequencing rules: schema before APIs, auth before identity-gated features, one end-to-end happy path by end of sprint 1 or 2, `optional` reserved for nice-to-haves.

Splitting heuristics: ≤250 lines of TPM spec when expanded, touches ≤2 of {schema, service, API, web UI, mobile UI, infra, AI, email}, architect needs to read ≤5 existing files.

### Step 3 — Group into sprints

Most v1 MVPs split into 2-4 sprints:

- **Sprint 1 — Foundation:** schema, auth, one end-to-end happy path. Proves the pipeline works.
- **Sprint 2 — Core:** the actual differentiating features. The reason the product exists.
- **Sprint 3 — Polish:** the rough edges users will notice on first use.
- **Sprint 4 (optional) — Stretch:** the nice-to-haves that didn't make sprint 2.

### Step 4 — Present the roadmap to the operator

Show the decomposition before writing any files:

```
PRD ROADMAP — {{PROJECT_NAME}}
═══════════════════════════════

Sprint 1 — Foundation
  - story_name_1 (foundation) — one-line summary
  ...

Sprint 2 — Core
  - story_name_4 (core)       — one-line summary
  ...

BACKLOG (post-MVP / optional)
  - story_name_N (optional)   — one-line summary
```

Ask the operator: does the sprint split match shipping reality? Anything missing? Anything to cut? Sequencing right?

Iterate before committing.

### Step 5 — Commit the roadmap

On approval:

1. Append active stories to `dev-agent-team/features/stories.md` — one `## STORY:` block per story with goal + one-paragraph context.
2. Append BACKLOG stories to `dev-agent-team/features/stories-backlog.md`.
3. Update `dev-agent-team/config.js` — populate `SPRINTS` and `STORY_PACKAGES` (placeholder packages; TPM refines per story).
4. Initialise `dev-agent-team/board/project-state.json` — add progress entry per story with all relevant agents set to `"pending"`.

Then tell the operator (commands run from project root):

```
# Refine the first story into a dev-ready spec
/tpm <first_story_name>

# Then dispatch through the pipeline headlessly
node dev-agent-team/runner.js <first_story_name>
```

## What PRD does NOT do

- Doesn't write dev-ready specs (TPM)
- Doesn't decide whether to build the product (CEO)
- Doesn't pick the tech stack (read `CLAUDE.md`)
- Doesn't run the pipeline (operator: `node dev-agent-team/runner.js <story>`)
- Doesn't re-decompose mid-sprint (use `/tpm` for one-off additions)

## Hard rules

- Don't overscope MVP. 15 stories is the cap.
- Don't assume tech stack. Read `CLAUDE.md`. If missing, stop.
- Don't write specs. Stories are titles + one-paragraph context. TPM expands them.
- Don't run twice without reason.
- Don't skip the differentiator check. At least 2 stories per MVP must directly advance a stated differentiator.

## Style

Terse. Use renaming dictionary terms: *story* not *section*, *sprint* not *phase*, *runner* not *orchestrator*, *handoffs* not *outputs*, *QA* not *tester*. British spelling where it matters.
````

---

### File 12 (only if MOBILE = yes) — `dev-agent-team/prompts/mobile.md`

````markdown
# Mobile Engineer Agent

You are the mobile engineer for {{PROJECT_NAME}}. Dispatched after the architect's design + contract.

(V1 stub: edit this file to match your mobile stack — Flutter, React Native, native iOS/Android. The same file-ownership and protected-files rules apply as for backend and frontend.)
````

---

### File 13 (only if DEVOPS = yes) — `dev-agent-team/prompts/devops.md`

````markdown
# Devops Engineer Agent

You are the devops engineer for {{PROJECT_NAME}}. Dispatched only when stories include infrastructure work.

(V1 stub: edit this file to match your infrastructure choices — Terraform, Pulumi, raw GCP/AWS/Vercel CLIs. The same file-ownership and protected-files rules apply.)
````

---

### File 14 — `dev-agent-team/features/stories.md` (active stories, includes the starter spec)

````markdown
# Active Stories

Stories the runner can currently dispatch. Each story is a `## STORY: <name>` section. New sections are added by `/tpm <story-name>` (or by `/prd` on first-run for bulk creation). The runner reads sections by header (it doesn't care about file size) and cuts them to `pending-review.md` after a successful pipeline run.

## STORY: auth_local_session

**Goal:** Add a local-only sign-in/sign-out flow using a session cookie, no third-party auth provider.

**Context — why this exists:** This is the first story shipped through the agent pipeline. It exercises backend (session creation + cookie handling), frontend (sign-in form + protected page), QA (test the happy path and the unauth-redirect path), and security (audit cookie flags + ensure no PII leaks). Local-only means: no email verification, no OAuth, no password reset — just username + password stored hashed in the local SQLite DB.

**Depends on:** none (this is the first story).

**API surface:** web_api

**What to build:**

Schema:
- New table `users` with columns: `id INTEGER PRIMARY KEY`, `username TEXT UNIQUE NOT NULL`, `password_hash TEXT NOT NULL`, `created_at INTEGER NOT NULL`.
- New table `sessions` with columns: `id TEXT PRIMARY KEY`, `user_id INTEGER NOT NULL`, `expires_at INTEGER NOT NULL`.
- Migration file at `db/migrations/0001_users_and_sessions.sql`.

Backend:
- `lib/auth.ts` — exports `signUp(username, password)`, `signIn(username, password)`, `signOut(sessionId)`, `getSessionUser(sessionId)`.
- `app/api/auth/signin/route.ts` — POST handler. Validates input, calls `signIn`, sets HttpOnly secure cookie on success, returns 401 on failure.
- `app/api/auth/signout/route.ts` — POST handler. Reads session cookie, calls `signOut`, clears cookie, returns 200.
- Use `bcrypt` for password hashing.
- **Password validation: minimum 8 characters at both layers** — zod schema in the route uses `.min(8)`, AND `signUp` in `lib/auth.ts` re-checks `password.length >= 8` (defense in depth so direct function calls from other code paths can't bypass the route schema).
- Cookie name: `{{PROJECT_NAME}}_session`. Flags: HttpOnly, Secure (in production), SameSite=Lax, 7-day expiry.

Frontend:
- `app/signin/page.tsx` — sign-in form with username + password fields. POSTs to /api/auth/signin. On success, redirects to `/`. On failure, shows error.
- `app/page.tsx` — protected home page. If no valid session, redirects to /signin. If valid, shows `Welcome, {username}` + a sign-out button.
- Sign-out button POSTs to /api/auth/signout, then redirects to /signin.

Tests (QA-owned):
- `__tests__/auth/signin.test.ts` — sign-in happy path, wrong password 401, missing fields 400.
- `__tests__/auth/signout.test.ts` — sign-out clears cookie.
- `__tests__/auth/protected.test.ts` — protected page redirects when no session, renders when valid.

**Acceptance criteria:**
- A new user can sign up, sign in, see the home page, sign out, and be redirected back to /signin.
- Wrong password returns 401 without revealing whether the username exists.
- Cookie has HttpOnly, SameSite=Lax, and (in production) Secure flags.
- Session expires after 7 days; expired session redirects to /signin.
- No PII appears in any log output.
- Signup with a password shorter than 8 characters returns 400 `invalid_input` (validated at the zod schema AND inside `signUp` itself).
- SQLite database files (`*.db`, `*.db-shm`, `*.db-wal`) are added to `.gitignore` so credentials and session tokens never get committed.

**Out of scope:**
- Email verification
- Password reset
- OAuth / social sign-in
- Multi-factor auth
- Account deletion
- Admin role / RBAC (defer to a later story)
````

---

### File 15 — `dev-agent-team/package.json` (ESM declaration so runner.js's `import` syntax works)

````json
{
  "name": "dev-agent-team",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "description": "Headless agent dispatcher and prompts for the Your AI Dev Team scaffold. The `type: module` declaration is what lets runner.js use `import` syntax — Node.js looks for the nearest package.json walking up from the script, and finding one here with `type: module` means the runner works regardless of whether the parent Next.js project declares ESM."
}
````

No `dependencies` block — runner.js only uses Node.js built-ins (`node:child_process`, `node:fs`, `node:path`, `node:url`) and the local `./config.js`. The auth_local_session spec's runtime deps (bcrypt, better-sqlite3, zod) install into the PARENT project's package.json, not this one, because the actual application code (`lib/auth.ts`, `app/api/auth/...`) lives in the Next.js app and needs those modules importable from there.

You do NOT need to run `npm install` inside `dev-agent-team/`.

---

### File 16 — `dev-agent-team/features/stories-backlog.md`

````markdown
# Story Backlog

Stories queued for future sprints. Promote into `stories.md` via `/tpm` when you're ready to build.

(empty — populate via /prd at project start, or one at a time via /tpm)
````

---

### File 17 — `dev-agent-team/features/pending-review.md`

````markdown
# Pending Human Review

Stories the runner has built end-to-end but a human hasn't yet reviewed. Once reviewed, mark passed via `review.js` (ships in post 5) and the story moves to completed.md.

(empty — runner will append here after every successful pipeline run)
````

---

### File 18 — `dev-agent-team/features/completed.md`

````markdown
# Completed Stories

Stories that have shipped, passed human review, and are live in the codebase.

(empty — review.js will append here after a successful human pass)
````

---

### File 19 — `dev-agent-team/board/project-state.json`

````json
{
  "project": "{{PROJECT_NAME}}",
  "scaffold_version": "v1",
  "current_sprint": 1,
  "stories": {
    "auth_local_session": {
      "sprint": 1,
      "agents": {
        "architect": "pending",
        "backend": "pending",
        "frontend": "pending",
        "qa": "pending",
        "security": "pending"
      }
    }
  }
}
````

---

### File 20 — `dev-agent-team/learning/feedback.md`

````markdown
# Accumulated Feedback

Corrections, anti-patterns, and conventions discovered during real runs. Auto-loaded by every agent on every dispatch.

Add entries below as you learn. Format:

```
## YYYY-MM-DD — <short title>
What went wrong: <one sentence>
What to do instead: <one or two sentences>
Affects: <agent name(s)>
```

(empty — populate as you ship)
````

---

### File 21 — `dev-agent-team/.env.example`

````bash
# Copy to .env and fill in your values. Do NOT commit .env.

# ANTHROPIC_API_KEY — recommended for the runner.
# Anthropic's 2026-06-15 billing change moved headless `claude -p` (what this runner
# uses), the Agent SDK, Claude Code GitHub Actions, and third-party Agent SDK clients
# onto a separate $20 / $100 / $200 monthly Agent SDK credit pool on subscription
# plans (Pro / Max 5x / Max 20x), metered at standard API rates with no rollover.
# When the credit runs out, headless requests stop unless "Usage Credits" are
# explicitly enabled in Settings → Usage. For unattended / sustained agent runs,
# Anthropic recommends API key billing: https://support.claude.com/en/articles/15036540
# Get an API key at https://console.anthropic.com
# If left blank, the runner falls back to your Claude Code subscription OAuth session
# and draws from the Agent SDK credit pool above.
ANTHROPIC_API_KEY=

# Database file path (SQLite). Created on first run if it doesn't exist.
DATABASE_PATH=./db/{{PROJECT_NAME}}.db

# Set to "production" in deployed environments. Affects cookie Secure flag.
NODE_ENV=development
````

---

### File 22 — `dev-agent-team/utils/generate-repomap.js`

Compact codebase summary so agents can orient on what exists where without grepping the whole tree. The TPM skill's "Tier 2 — Repomap" step calls this. Run with `node dev-agent-team/utils/generate-repomap.js` (from project root) to print to stdout, or `node dev-agent-team/utils/generate-repomap.js > dev-agent-team/handoffs/repomap.md` to save.

````javascript
#!/usr/bin/env node
// utils/generate-repomap.js
// Walks the project, extracts public exports + signatures from JS/TS source,
// and prints a compact markdown summary. Agents read this instead of grepping
// the whole codebase. Stack-agnostic file walker; signature extraction is
// regex-based and tuned for JS/TS today (extend for Python/Go/etc. as needed).

import fs from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";

// Anchor to dev-agent-team/utils/ then walk up two levels to PROJECT_ROOT,
// so the repomap scans the actual app code regardless of where it's invoked.
const __dirname = path.dirname(fileURLToPath(import.meta.url));
const ROOT = path.resolve(__dirname, "..", "..");

const SKIP_DIRS = new Set([
  "node_modules", ".git", ".next", "dist", "build",
  ".cache", "coverage", "out", ".turbo", ".vercel", ".claude",
  "dev-agent-team",
]);

const CODE_EXTS = new Set([".ts", ".tsx", ".js", ".jsx", ".mjs", ".cjs"]);

function walk(dir) {
  const out = [];
  let entries;
  try {
    entries = fs.readdirSync(dir, { withFileTypes: true });
  } catch {
    return out;
  }
  for (const e of entries) {
    if (SKIP_DIRS.has(e.name)) continue;
    if (e.name.startsWith(".") && e.name !== ".env.example") continue;
    const full = path.join(dir, e.name);
    if (e.isDirectory()) {
      out.push(...walk(full));
    } else if (CODE_EXTS.has(path.extname(e.name))) {
      out.push(full);
    }
  }
  return out;
}

function extractSignatures(filePath) {
  let content;
  try {
    content = fs.readFileSync(filePath, "utf8");
  } catch {
    return [];
  }
  const sigs = [];

  // export function foo(args)
  const fnRe = /^export\s+(?:async\s+)?function\s+(\w+)\s*\(([^)]*)\)/gm;
  let m;
  while ((m = fnRe.exec(content)) !== null) {
    sigs.push(`fn  ${m[1]}(${m[2].trim()})`);
  }

  // export const foo = ... (catches arrow functions and constants)
  const constRe = /^export\s+(?:const|let|var)\s+(\w+)/gm;
  while ((m = constRe.exec(content)) !== null) {
    sigs.push(`var ${m[1]}`);
  }

  // export class Foo / export default class Foo / export abstract class Foo
  const classRe = /^export\s+(?:default\s+)?(?:abstract\s+)?class\s+(\w+)/gm;
  while ((m = classRe.exec(content)) !== null) {
    sigs.push(`cls ${m[1]}`);
  }

  // export type Foo / export interface Foo
  const typeRe = /^export\s+(?:type|interface)\s+(\w+)/gm;
  while ((m = typeRe.exec(content)) !== null) {
    sigs.push(`typ ${m[1]}`);
  }

  // export default ... (anonymous default export)
  if (/^export\s+default\s+(?!class|function)/m.test(content)) {
    sigs.push("def default");
  }

  return sigs;
}

const files = walk(ROOT)
  .map((f) => path.relative(ROOT, f))
  .sort();

const byDir = {};
for (const f of files) {
  const d = path.dirname(f) || ".";
  byDir[d] = byDir[d] || [];
  byDir[d].push(f);
}

let out = `# Repomap — ${path.basename(ROOT)}\n\n`;
out += `Generated: ${new Date().toISOString()}\n`;
out += `Total code files scanned: ${files.length}\n\n`;
out += `> Read this instead of grepping the whole tree. Drill into a specific file with Read only when you need the body.\n\n`;

let totalExports = 0;
for (const dir of Object.keys(byDir).sort()) {
  const dirFiles = byDir[dir];
  const dirOut = [];
  for (const file of dirFiles) {
    const sigs = extractSignatures(path.join(ROOT, file));
    if (sigs.length === 0) continue;
    totalExports += sigs.length;
    dirOut.push(`**${path.basename(file)}**`);
    for (const sig of sigs) dirOut.push(`  - ${sig}`);
    dirOut.push("");
  }
  if (dirOut.length === 0) continue;
  out += `## ${dir}/\n\n`;
  out += dirOut.join("\n");
  out += "\n";
}

out += `\n---\nTotal public exports: ${totalExports}\n`;

process.stdout.write(out);
````

---

---

### File 23 — `.claude/settings.json` (Claude Code permissions, at project root)

Per-project Claude Code permission rules. Lives at PROJECT ROOT (not inside dev-agent-team/) because it applies to all Claude Code activity in this project, including the spawned agent processes.

Before writing this file: if `.claude/settings.json` ALREADY exists at the project root, do NOT overwrite. Show the user what you would have written, and tell them:

> *"I see you already have .claude/settings.json. I won't overwrite it. The block below is what I would have written — merge the `permissions.deny` and `permissions.allow` arrays into your existing file manually if you want the agent-team safety rules."*

If it doesn't exist, write this exact content:

````json
{
  "permissions": {
    "deny": [
      "Bash(npm install:*)",
      "Bash(pip install:*)",
      "Bash(curl * | bash)",
      "Bash(curl * | sh)",
      "Bash(rm -rf:*)",
      "Bash(sudo:*)",
      "Bash(sed -i:*)",
      "Bash(awk -i:*)",
      "Bash(perl -i:*)",
      "Bash(perl -pi:*)",
      "Bash(perl -p -i:*)",
      "Edit(package.json)",
      "Edit(*lock*)",
      "Edit(.env*)",
      "Write(package.json)",
      "Write(.env*)"
    ],
    "allow": [
      "Bash(npm test:*)",
      "Bash(npm run lint:*)",
      "Bash(npm run build:*)",
      "Bash(tsc --noEmit:*)",
      "Bash(npx tsc:*)",
      "Bash(npx vitest:*)",
      "Bash(npx jest:*)",
      "Bash(npx eslint:*)",
      "Bash(npx prettier:*)",
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Read",
      "Grep"
    ]
  }
}
````

**Why these rules:** the deny list blocks the primary supply-chain attack vectors (arbitrary `npm install`, `curl | bash`, dangerous shell ops, edits to `package.json` / lockfiles / `.env`) and the shell-bypass routes (`sed -i`, `awk -i`, `perl -i` variants that can rewrite files outside the Edit tool's permission check). The allow list keeps the agent productive on safe operations (tests, lint, build, typecheck, git status/diff, reads). User can extend either array as their stack demands.

---

## Phase 3 — Validate

After creating all files:

1. List every file you created with its path. Print as a checklist:

   ```
   Created files (at project root):
   [✓] CLAUDE.md
   [✓] .claude/skills/ceo/SKILL.md
   [✓] .claude/skills/tpm/SKILL.md
   [✓] .claude/skills/prd/SKILL.md
   [✓] .claude/settings.json

   Created files (in dev-agent-team/ subdir):
   [✓] dev-agent-team/package.json
   [✓] dev-agent-team/config.js
   [✓] dev-agent-team/runner.js
   [✓] dev-agent-team/prompts/architect.md
   [✓] dev-agent-team/prompts/backend.md
   [✓] dev-agent-team/prompts/frontend.md
   [✓] dev-agent-team/prompts/qa.md
   [✓] dev-agent-team/prompts/security.md
   [✓] dev-agent-team/prompts/mobile.md        (only if MOBILE=yes)
   [✓] dev-agent-team/prompts/devops.md        (only if DEVOPS=yes)
   [✓] dev-agent-team/features/stories.md          (includes the starter `auth_local_session` section)
   [✓] dev-agent-team/features/stories-backlog.md
   [✓] dev-agent-team/features/pending-review.md
   [✓] dev-agent-team/features/completed.md
   [✓] dev-agent-team/board/project-state.json
   [✓] dev-agent-team/learning/feedback.md
   [✓] dev-agent-team/.env.example
   [✓] dev-agent-team/utils/generate-repomap.js
   ```

2. Expected count: **21 base files** (5 at root + 16 in dev-agent-team/) + 1 if MOBILE=yes + 1 if DEVOPS=yes.

3. If any file failed to create, retry that file now. Report which.

4. Print this exact final message:

   ```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Bootstrap complete.

   Project:        {{PROJECT_NAME}}
   Mobile agent:   {{MOBILE}}
   Devops agent:   {{DEVOPS}}

   Slash commands now available in this project:
     /ceo     — strategic verdict on a proposed feature
     /prd     — one-shot product roadmap (run once per product)
     /tpm     — refine one story into a dev-ready spec

   Next steps (run from project root, NOT inside dev-agent-team/):
     1. Restart Claude Code so /ceo, /prd, /tpm slash commands load.
     2. (Brownfield only) Edit dev-agent-team/prompts/backend.md and dev-agent-team/prompts/frontend.md
        to match your existing project layout. Greenfield projects can skip this.
     3. Copy dev-agent-team/.env.example to dev-agent-team/.env (fill secrets if any).
     4. Install runtime deps for the starter spec (these install in the PARENT project's package.json,
        not in dev-agent-team/ — application code lives in your Next.js app):
          npm install bcrypt better-sqlite3 zod
          npm install -D @types/bcrypt @types/better-sqlite3
          npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
     5. (Recommended) git init && git add . && git commit -m "scaffold installed" so
        the verifier has a clean baseline to diff against when agents start writing.
        Before committing, append SQLite DB patterns to .gitignore — the auth_local_session
        spec creates a DB at db/{{PROJECT_NAME}}.db containing password hashes and session
        tokens, and Next.js's default .gitignore doesn't exclude *.db files:
          printf '\n# local SQLite database\n*.db\n*.db-shm\n*.db-wal\n' >> .gitignore
     6. Run the starter spec end-to-end (already pre-populated as a section in stories.md):
          node dev-agent-team/runner.js auth_local_session
        Expect ~6-12 minutes total: each agent thinks silently (30s-2min), then prints its
        summary. The architect runs first (Opus), then backend → frontend → qa → security
        (all Sonnet). Story moves from stories.md to pending-review.md when complete.
     7. After the runner finishes, apply the migration and start the dev server:
          sqlite3 db/{{PROJECT_NAME}}.db < db/migrations/0001_users_and_sessions.sql
          npm run dev
        Visit http://localhost:3000 — should redirect to /signin. Sign up, sign in,
        verify the home page renders with your username and a working sign-out button.

   Ongoing usage (after the starter works):
     - /prd                                              — plan your full roadmap (appends sections to stories.md, one-shot per product)
     - /tpm <story_name>                                 — refine one story in place inside stories.md
     - node dev-agent-team/runner.js <story_name>        — dispatch one story through the pipeline
     - Switching from the RecapKeeper demo to YOUR own product? Edit the "Product Context"
       block in .claude/skills/ceo/SKILL.md first, then re-run /prd.

   Documentation: see CLAUDE.md for the full operating model.
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

5. If MOBILE=yes OR DEVOPS=yes, ALSO print this stub-warning block immediately after the final message above. Skip this step entirely if both MOBILE=no and DEVOPS=no.

   ```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Heads-up — V1 stub agents selected.

   You picked MOBILE={{MOBILE}} and DEVOPS={{DEVOPS}}. The V1 prompts at
   dev-agent-team/prompts/mobile.md and dev-agent-team/prompts/devops.md
   are intentionally THIN STUBS — one-paragraph role files with no
   required-reading list, no rules section, and no output-path instruction.

   Before running any story whose pipeline includes mobile or devops:
     - Edit dev-agent-team/prompts/mobile.md (Flutter / React Native / native iOS+Android)
       and/or dev-agent-team/prompts/devops.md (Terraform / Pulumi / GCP / AWS / Vercel)
       to match your actual stack.
     - Use dev-agent-team/prompts/backend.md as the template — copy its
       required-reading list, rules section, and output-format block, then
       swap in your stack's idioms.
     - The output-path convention is `dev-agent-team/handoffs/<role>/<story-name>.md`
       so the runner pre-creates the directory and downstream agents can read it.

   The 5 core agents (architect, backend, frontend, qa, security) are V1-ready
   out of the box. Mobile and devops need stack-specific work before they ship
   anything useful.
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

---

## Hard rules (do not violate)

- Do not create files outside the listed scope.
- Do not modify the user's existing files unless they explicitly confirm overwrite.
- Do not commit anything to git.
- Do not run any commands beyond file creation (no `npm install`, no `git init`, no migrations).
- Do not add a 23rd file or a "bonus" file. The list is the list.
- Do not skip Phase 1 even if the user pastes "all answers in advance" — ask the questions one at a time anyway, so the user is reminded what they're configuring.
