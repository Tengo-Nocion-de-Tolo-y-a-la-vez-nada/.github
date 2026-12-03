# Contributing

Thanks for helping. This guide applies to every repo in the org unless that repo has its own `CONTRIBUTING.md`.

English or Spanish are both fine for issues, PRs and reviews.

## Before you code

- **Small fix** (typo, obvious bug): open a PR directly.
- **Anything else**: open or comment on an issue first, so nobody builds the same thing twice or something we won't merge.
- **New project idea**: start a thread in [Discussions](https://github.com/orgs/Tengo-Nocion-de-Tolo-y-a-la-vez-nada/discussions).

## Setup

Every repo follows the [org stack](docs/stack.md):

```bash
bun install
bun dev
```

If that needs a paid account or a secret to work, that's a bug. Please report it.

## Pull requests

- Keep each PR to one logical change, and keep it small.
- `bun run lint`, `bun run typecheck` and `bun run test` must pass. CI runs them too.
- For UI changes, include a screenshot or a short video.
- Update `en` and `es` copy together. Other locales come through Weblate.
- Don't add a new dependency unless the platform or an existing dependency can't do the job. Say why in the PR.
- Use [Conventional Commits](https://www.conventionalcommits.org) for PR titles (`feat:`, `fix:`, `docs:`…). We squash-merge.

Contributions made with AI coding agents are welcome. Every repo has an `AGENTS.md` that your agent should read. You are responsible for every line you submit: read it, run it, and test it. Maintainers can close large, low-effort AI-generated PRs. See [docs/ai.md](docs/ai.md).

Maintainers can mention `@claude` on any issue or PR to have it investigate, implement or review.

## Data contributions

Datasets (origins, varieties, producers, cafés…) are licensed CC BY 4.0. Only contribute data you have the right to share, and add its source to `data/SOURCES.md`.

## Licensing

By contributing, you agree that your code is released under the repo's license (MIT unless stated otherwise) and that your data and content are released under CC BY 4.0.
