# Starting a new project

Agents can run this whole checklist with the `new-project` skill from the [org plugin](../plugins/tengo-nocion).

## 1. Propose it

Open a Discussion in **Ideas** that covers:

- **Who in the coffee chain it serves** (producer, importer, roaster, café, barista, drinker) and what's hard for them today.
- **The smallest useful version** (what ships in 2–4 weeks).
- **Data:** what it reads and publishes, where the data comes from, and its license.
- **Whether it fits the [stack](stack.md)**, and any divergence with the reason.

The project starts once there's maintainer consensus (see [GOVERNANCE.md](../GOVERNANCE.md#decisions)).

## 2. Create the repo

- Name it in lowercase kebab-case after what it is, not a brand (`cupping-form`, `coffee-origins-data`). Give it a one-line description and topics (`coffee`, `specialty-coffee`, plus the stack).
- Make it public from day one, with license `MIT` (code). Add `data/LICENSE` (CC BY 4.0) if it holds data.
- In repo settings: squash merge only, with the PR title as the commit message. Turn on auto-delete of head branches, Discussions off (use the org's), and private vulnerability reporting.
- Protect `main` with the repo ruleset in [`templates/ruleset-main.json`](../templates/ruleset-main.json): PR required, squash only, no force push, no deletion. Org-wide rulesets need the paid Team plan, so every repo gets its own. Once the first CI run passes, add CI as a required status check.
- Security (Dependabot, secret scanning, push protection, private vulnerability reporting, CodeQL) applies automatically: the org's "OSS default" security configuration is the default for new public repos.

## 3. Bootstrap

- Set up the Bun monorepo layout from [stack.md](stack.md#repo-layout), so that `bun install && bun dev` works with no secrets.
- Copy [`templates/AGENTS.md`](../templates/AGENTS.md) and fill it in. Add a `CLAUDE.md` containing `@AGENTS.md`.
- Add `.env.example`, `.gitignore` (including `.env*`, `.tmp/` and build output) and `.github/dependabot.yml` (bun and github-actions, weekly, grouped).
- Add the **Bun CI** workflow from Actions → New workflow.
- Write a README that covers what it is, who it's for, a screenshot, how to run it, and its license.

## 4. Ship

- Deploy to `<project>.<org-domain>` through CD on merge, with Sentry on every runtime.
- If it has data or actions: publish `/openapi.json`, an MCP server and `/llms.txt` (see [ai.md](ai.md)).
- Label 3–5 issues `good first issue` so newcomers have a way in.
- Announce it in Discussions.
