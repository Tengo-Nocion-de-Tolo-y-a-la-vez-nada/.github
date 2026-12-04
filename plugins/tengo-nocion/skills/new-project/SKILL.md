---
name: new-project
description: Bootstrap a new repo in the Tengo Noción de Tolo y a la vez nada org following the org stack — Bun monorepo, AGENTS.md, CI, Dependabot, repo settings. Use when asked to start, create, scaffold or bootstrap a new org project or repo.
---

# New org project

The source of truth is https://github.com/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github. Read `docs/new-project.md`, `docs/stack.md` and `docs/engineering.md` there first (`gh api repos/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github/contents/<path> --jq .content | base64 -d`). Follow them, not your memory.

## Before creating anything

1. Confirm that an approved Discussion exists for the project, and get its link. If there isn't one, draft the proposal (who it serves, smallest useful version, data and license, stack fit) and stop.
2. Confirm the repo name (lowercase kebab-case, descriptive) and whether it will hold data.
3. Creating a public repo is outward-facing, so confirm with the user before running `gh repo create`.

## Create and configure

```bash
gh repo create Tengo-Nocion-de-Tolo-y-a-la-vez-nada/<name> --public --license mit --description "<one line>" --clone
gh repo edit Tengo-Nocion-de-Tolo-y-a-la-vez-nada/<name> --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge --add-topic coffee --add-topic specialty-coffee
gh api repos/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github/contents/templates/ruleset-main.json --jq .content | base64 -d | gh api -X POST repos/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/<name>/rulesets --input -
```

Security features come from the org's "OSS default" code security configuration, which applies automatically to new public repos. Check it with `gh api repos/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/<name>/code-security-configuration --jq .configuration.name`.

Set squash commits to use the PR title: `gh api -X PATCH repos/<org>/<name> -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY`.

## Bootstrap the code

- The Bun monorepo layout comes from `docs/stack.md`. Create only the apps the first version needs; don't create empty `apps/` "for later".
- Copy the versions from a root `catalog` and set `packageManager` to the current Bun.
- Copy `templates/AGENTS.md` into the repo and fill in every `<…>`. Add a `CLAUDE.md` containing `@AGENTS.md`.
- Add `.env.example`, a `.gitignore` covering `.env*`, `.tmp/`, `node_modules` and build output, and `.github/dependabot.yml` (ecosystems `bun` and `github-actions`, weekly, grouped).
- Add `.github/workflows/ci.yml` from `workflow-templates/ci.yml`, replacing `$default-branch` with `main`.
- If the repo holds data, add `data/LICENSE` (CC BY 4.0), `data/SOURCES.md` and a JSON Schema per dataset.

## Done means

- `bun install && bun dev` works on a clean clone with no `.env`.
- `bun run lint && bun run typecheck && bun run test` pass locally, and CI is green on the first PR.
- The README covers what it is, who it's for, how to run it, and the license.
- Report back with the repo URL and anything left for the user (domain, Sentry project, secrets).
