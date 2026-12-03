# AGENTS.md

<!-- Template: copy to every new repo, add `CLAUDE.md` containing `@AGENTS.md`, then replace the <angle brackets>. Delete this comment. -->

Guidance for humans and coding agents working in this repo. Org-wide rules live in https://github.com/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github (`docs/stack.md`, `docs/ai.md`); this file only adds what is specific here. Org rules: `docs/engineering.md`. Claude Code users install the org plugin: `/plugin install tengo-nocion --marketplace Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github`.

## Product

<One paragraph: what this is, who in the coffee chain it serves, and what "done" looks like for them.>

Locales: Lingui, `en` source + `es` updated in the same change. Other locales come from Weblate; don't edit them by hand.

## Commands

Bun only (never npm/yarn/pnpm).

- `bun install` — must work with no secrets.
- `bun dev` — runs everything locally with mocks/fallbacks for any external service.
- `bun run lint` / `bun run typecheck` / `bun run test` / `bun run format` — all workspaces.
- `bun run --filter <workspace> <script>` — one workspace.

## Architecture

<apps/ and packages/ map, one line each. Which API routes exist, where data lives, what the MCP server exposes.>

## Rules

- Follow the org stack; any divergence is documented here with the reason.
- Touch only what the task requires. No new dependency without checking the platform and existing deps first.
- No personal data, keys or production data in the repo, prompts, fixtures or logs.
- Data under `data/` is CC BY 4.0; every source is credited in `data/SOURCES.md`.
- "Done" needs evidence: green lint/typecheck/tests, plus a screenshot for UI or a real response for API changes.

## Ask first

- Production deploys outside the CD pipeline, database migrations, deleting data.
- Adding a paid service or anything that needs a new secret.
- Changing licenses or `data/` sources.
