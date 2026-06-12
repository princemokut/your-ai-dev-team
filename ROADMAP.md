# Roadmap

What each post in the series covers and ships, week by week. Tied to the [Your AI Dev Team LinkedIn series](https://www.linkedin.com/in/princemokut/).

Status values: `planned`, `in progress`, `shipped`.

## Cadence

Weekly, Tuesdays. Twelve posts. Each one covers one topic and ships one concrete addition: a file in this repo, a patch prompt, or a RecapKeeper-repo story commit.

If I am burned out by week 10, post 11 can be deferred to a follow-up bonus post; the 12-week retrospective still closes the arc.

---

<a id="post-1"></a>
### Week 1 — Why I stopped shipping features alone

Status: `shipped` (2026-04-28)

What the post covers: why one-long-chat workflows break after a weekend, and why splitting the work across specialised agents fixes the three problems I kept hitting (stale context, lost work, skipped testing).

Deliverable: this README, this ROADMAP, the LICENSE. No code yet.

---

<a id="post-2"></a>
### Week 2 — What an AI dev team actually looks like (the 7-agent pattern)

Status: `shipped` (2026-05-05)

What the post covers: the mental model. Pipeline agents vs interactive agents. Why order matters (architect first, security last). Where each role sits.

Deliverable: the pipeline diagram embedded in the post. No code in this repo yet.

---

<a id="post-3"></a>
### Week 3 — The two agents you chat with, and the five that run silently

Status: `shipped` (2026-05-12)

What the post covers: strategy and requirements are dialogue (CEO + TPM skills); building is dispatch (the 5-agent pipeline). Specs need a human making the call because a wrong spec compounds across every downstream phase. Execution after the spec definitions run headless — the verifier, contracts, and state-on-disk catch anything that breaks the contract before the next agent sees it.

Deliverable: the post itself (no standalone files in this repo). The CEO, TPM, and PRD skill bodies all ship in week 4 via the bootstrap, which generates them at install time.

---

<a id="post-4"></a>
### Week 4 — Build your own AI dev team in 10 minutes

Status: `shipped` (2026-06-09)

**Where the full pipeline starts running against your own project.** Weeks 1-3 give you the mental model and the architecture. Week 4 is where the bootstrap installs the runner and the 7 agents into your own project.

What the post covers: the bootstrap prompt. Drop it into Claude Code at the root of any project, answer seven questions, get a working 7-agent scaffold.

Deliverable: `bootstrap-prompt.md` and `SETUP.md`. The bootstrap generates the rest at install time: five headless agents (architect, backend, frontend, QA, security) wired to a deterministic verifier and a `runner.js` dispatcher, two interactive skills (`/ceo`, `/tpm`) plus an optional `/prd` skill for initial roadmap generation, the starter `auth_local_session` story in `dev-agent-team/features/stories.md`, and `board/project-state.json` to track progress across crashes.

---

<a id="post-5"></a>
### Week 5 — How to write a spec your AI architect can actually build

Status: `planned`

What the post covers: spec format. Goal, Context, Depends on, API surface, What to build, Acceptance, Out of scope. Common spec failures and what makes one architect-ready. A before-and-after on a real RecapKeeper story. Long specs could be a problem.

Deliverable: a spec format template baked into the TPM skill section of `bootstrap-prompt.md`. The post walks through a real RecapKeeper story as a before-and-after example.

---

<a id="post-6"></a>
### Week 6 — I just ran my agent team for the first time. Here is what broke.

Status: `planned`

What the post covers: the real first-run failures. Verifier false-positives. Architect over-designing. Cost surprises. How to diagnose each.

Deliverable: RecapKeeper's first story shipped (visible as commits in the RecapKeeper repo). Annotated runner logs in the post itself.

---

<a id="post-7"></a>
### Week 7 — Paying for Opus and Sonnet differently. Here is my cost architecture.

Status: `planned`

What the post covers: model tiering as it actually evolved. The original split (Opus for architect, Sonnet for everyone else) held for a few runs, then `backend_engineer` was promoted to Opus after Sonnet drift on real production code, and a reviewer agent (Opus) was added to grade engineer output against the architect's `contract.json`. Real cost math per story. Anthropic's 2026-06-15 Agent SDK billing change reframes which workloads belong on subscription vs API.

Deliverable: updates to the `MODELS` map and reviewer-agent sections of `bootstrap-prompt.md`. A cost table for three RecapKeeper stories in the post, including the Opus-backend promotion and reviewer-agent additions.

---

<a id="post-8"></a>
### Week 8 — How to keep context across sessions when your AI forgets every Monday

Status: `planned`

What the post covers: how agents orient in a 50k-line codebase without globbing it. Repomap regenerated between engineering phases. Per-folder `.context.md` auto-updated after each phase. Reading order: repomap, `.context.md`, file plus neighbors, grep. Story lifecycle (`stories.md` → `pending-review.md` → `completed.md`) and `feedback.md` accumulation across runs.

Deliverable: `patch-context-and-repomap.md` — a self-contained patch prompt that ports the per-folder `.context.md` updater (currently missing from the bootstrap), wires both generators into the runner's post-phase loop, updates each agent's required-reading list to name the 4-tier hierarchy, generates the initial `.context.md` set on first run, and adds `.context.md` to `.gitignore` (they're regenerated artifacts, not source).

---

<a id="post-9"></a>
### Week 9 — The 3-hour debugging story I would not write if I were not trying to help

Status: `planned`

What the post covers: a deep failure walkthrough from the RecapKeeper build. Thought process, dead ends, the fix. Where the safety nets (protected files, test-file boundary, coverage check) either caught or missed the issue.

Deliverable: the failure walkthrough as a post, with the fix commit linked from the RecapKeeper repo.

---

<a id="post-10"></a>
### Week 10 — This architecture is the wrong tool for these 5 problems

Status: `planned`

What the post covers: honest constraints. Tight deadlines. Single-file fixes. Highly regulated code. Greenfield MVPs with unclear requirements. Exploratory research. What to use instead for each.

Deliverable: a `LIMITATIONS.md` with the five scenarios and what beats agentic dev in each.

---

<a id="post-11"></a>
### Week 11 — What my security agent caught (and what it deliberately didn't fix)

Status: `planned`

What the post covers: Checkmarx's 2026 *Future of AppSec in the Era of AI* report finds high-AI-adoption orgs ship vulnerable code at 3.4x the rate of lower-adoption orgs. The gap isn't the AI; it's that security execution hasn't moved to machine speed. What the in-pipeline security agent caught on a real RecapKeeper run (2 HIGH, 4 LOW, plus real positives), what got back-ported into the bootstrap spec, and the 4 LOW findings V1 deliberately ships with reasons documented.

Deliverable: a `SECURITY.md` documenting the 4 LOW findings V1 ships (rate limiting on auth endpoints, bcrypt's 72-byte truncation, single-session sign-out, signup enumeration via 409 vs 400) with reasoning for each. The auth_local_session security audit as a worked-example reference. Updates to the security agent prompt section of `bootstrap-prompt.md` informed by the receipt.

---

<a id="post-12"></a>
### Week 12 — 3 months in: what worked, what did not, what is next

Status: `planned`

What the post covers: retrospective. Repo stats (forks, stars, issues). Honest self-critique. What I would change if I did this again.

Deliverable: a `RETROSPECTIVE.md`. Timeline of the 12 weeks, three-bullet honest assessment.

---

## Notes

- **If you are a reader following along:** the repo was deliberately thin until week 4. That was by design, not by accident. From week 4 onwards the bootstrap is real and the scaffold is runnable; each subsequent week adds another concrete piece you can clone, read, or fork.
