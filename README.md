# Your AI Dev Team

A build-in-public template repo for running a product with a small team of AI agents instead of a single chat session.

This is the companion repo to a 12-week LinkedIn series. Each week, one post. Each post, one addition here you can clone, read, fork. By week 12 this repo is a working scaffold you can point at any project, greenfield or brownfield, and have a governed AI dev team running against it.

## Who this is for

- Founders and builders who want to leverage AI beyond a single chat tab.
- Mid-level and senior devs curious about what agentic workflows look like in real projects, not demos.
- Engineering managers figuring out how their team should adopt AI.
- Anyone who has hit the "my session forgot everything after the weekend" wall.

Not for people who want a polished framework with enterprise support. This is a teaching artifact. MIT, fork freely, no support promised.

## What it will grow into

A scaffold that drops into any project and gives you:

- A pipeline of five non-interactive agents (architect, backend engineer, frontend engineer, QA, security) that read a spec and ship code end to end.
- Two interactive agents, a CEO and a TPM (technical product manager), that sit in front of the pipeline where strategy and requirements happen as dialogue. An optional PRD helps create full initial specs for the project
- An optional devops agent that joins the pipeline only when you start deploying the result, not during local builds.
- A project-state file on disk tracking each agent's progress per section, so a laptop crash or a two-day break does not lose context.
- A repomap + per-folder context files so your agents orient without globbing the world.
- A bootstrap prompt that customises the scaffold for your stack in under 10 minutes.

The case study I build alongside the series is **RecapKeeper**, a stripped-down meeting-task tracker. Runs locally, no sensitive data, exercises agent roles. Readers follow along and mirror the pattern against their own project.

## Where this is going

12 weekly posts. Posts 1-4 are shipped: the mental model, the 7-agent pattern, the two interactive skills, and the bootstrap prompt that drops it all into your project. Posts 5-9 build RecapKeeper story by story, adding spec format, cost architecture, context memory, and protected-file enforcement as concrete additions to the repo. Posts 10-12 close with honest constraints, what the security agent caught (and didn't), and a 3-month retrospective.

Full week-by-week detail in [ROADMAP.md](./ROADMAP.md). Each week adds something you can clone, read, or fork.

## Follow along

- LinkedIn series: search `#YourAIDevTeam` or follow my [LinkedIn profile](https://www.linkedin.com/in/princemokut/).
- Watch this repo (top right) to see weekly diffs. Each post maps to one commit or one tag.
- Star the repo if the idea resonates. It helps others find the series.

## Use this repo

Post 4 is live. The bootstrap is a single copy-pasteable prompt.

1. Open Claude Code (or any Claude surface, including claude.ai chat or GitHub Copilot Chat with Claude selected) at the root of a new or empty project.
2. Paste the entire contents of [bootstrap-prompt.md](./bootstrap-prompt.md). Answer 7 questions.
3. About 10 minutes later, the 7-agent scaffold is installed: 5 headless agents (architect, backend, frontend, QA, security) wired to a deterministic verifier, plus 2 interactive skills (`/ceo`, `/tpm`) and a `runner.js` dispatcher.

[SETUP.md](./SETUP.md) has the full step-by-step, including creating the Next.js project to install into and running your first feature end-to-end with `node dev-agent-team/runner.js auth_local_session`.

The runner uses the Claude Code CLI in headless mode. Use a Claude Pro / Max / Team subscription (cheaper) or an Anthropic API key. The bootstrap prompt itself works in any Claude surface; only the headless runner needs CLI auth.

If you want to roll your own without the bootstrap, the pattern is simple. One runner script dispatches a pipeline of agents. Each agent has a system prompt, a narrow tool allow-list, and a clear scope. A project-state file tracks progress per spec on disk. The architect designs, engineers build, QA covers boundaries, security audits. That is most of it.

## License

MIT. See [LICENSE](./LICENSE).

No support. No promises this keeps pace with Claude Code or SDK changes after the series ends. Fork it, adapt it, ship with it.

## About

Written by [Prince Mokut](https://www.linkedin.com/in/princemokut/). Engineering manager, 12+ years in IT, Cloud, and DevOps. Currently lead an AI team at MTN. LinkedIn Learning instructor, 71k+ learners, courses used at 12+ US universities.
