---
name: org-review
description: Review a diff or PR in a Tengo Noción de Tolo y a la vez nada repo against the org rules (stack, engineering, AI, privacy, i18n). Use when asked to review a PR or changes in an org repo, or before opening a PR there.
---

# Org review

Review the diff (`gh pr diff <n>` or `git diff origin/main...HEAD`) against the repo's `AGENTS.md` first, then these org rules. Report only real problems, one line each: `file:line — problem — fix`. If nothing is wrong, say so in one line. Don't comment on style that oxlint and `bun fmt` already handle.

## Blockers

- **Secrets or personal data:** secrets, `.env` values, or personal data in code, fixtures, logs, Sentry events or prompts.
- **Local runs:** `bun install` or `bun dev` now needs a key or paid account, with no mock or fallback.
- **Data:** new data without a license or source in `data/SOURCES.md`, or producer data published without consent fields.
- **Copy:** user-facing strings not wrapped by Lingui, or `en` copy changed without `es`.
- **API:** a breaking change on an existing `/v1` route, errors not in the `{ error: { code, message } }` shape, or lists without cursor pagination.
- **Migrations:** a migration that drops or renames something in the same PR as the code that stops using it.
- **Accessibility:** inputs without labels, interactive elements a keyboard or screen reader can't reach, or information shown by color alone.
- **AI calls:** a model call that doesn't go through AI Gateway, has no rate limit, or has no deterministic mock when the key is missing.

## Simplicity

- A new dependency where the platform, stdlib or an existing dependency already does the job.
- Abstractions with one implementation, config for values that never change, or code written "for later".
- A barrel `index.ts`, `any`, classes where plain functions do the job, or comments that narrate the code.

## Evidence

- **Bug fixes:** each one needs a test that fails without the fix.
- **UI and API changes:** UI changes need a screenshot in the PR, and API changes need a real response or a request-level test.
- **PR scope:** one logical change, with a Conventional Commit title.

Rules in full: https://github.com/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github/blob/main/docs/engineering.md
