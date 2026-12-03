# Tech stack

This is the default stack for every project in the org. It's the stack the maintainers already ship to production in coffee apps (a café ordering app, a coffee passport, a café directory, a cupping app and a brewing journal), so we know where it breaks.

A project can diverge from it, but it has to say why in its README.

## Principles

1. **Anyone can clone and run it.** `bun install && bun dev` works with no paid accounts and no secrets. Anything that needs a key gets a local fallback or a mock.
2. **Free to host forever.** Every project has to fit inside free tiers or open source programs (see [free-for-oss.md](free-for-oss.md)). If it can't, that's a design problem, not a budget problem.
3. **Open data, open formats.** Data is plain JSON, CSV or Postgres that you can export. No lock-in on anything the community contributes.
4. **Global by default.** Every user-facing string is translatable from day one, with English as the source and Spanish shipped in the same change.
5. **Boring and few.** One way to do each thing across all repos, so a contributor who learns one repo knows them all.

## The stack

| Layer           | Choice                                                                                                         | Why                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Language        | TypeScript (strict)                                                                                            | One language from the API to mobile                                          |
| Runtime and package manager | [Bun](https://bun.sh), with workspaces and a root `catalog` for versions                         | Fast installs, one tool, versions pinned in one place                        |
| Lint and format | [oxlint](https://oxc.rs) and `bun fmt`                                                                         | Fast, near-zero config                                                       |
| API             | [Hono](https://hono.dev) on [Cloudflare Workers](https://workers.cloudflare.com), validated with zod, typed RPC client (`hc`) | Runs at the edge, free tier, end-to-end types without codegen     |
| Database        | Postgres on [Neon](https://neon.com) through [Drizzle](https://orm.drizzle.team) (connected with Hyperdrive). Use D1 for small single-Worker apps | Plain SQL you can export and migrate, branching for previews |
| Storage and cache | Cloudflare R2 (images, dumps) and KV (cache)                                                                 | No egress fees                                                               |
| Web             | [React Router v7](https://reactrouter.com) (framework mode) on Workers via `@cloudflare/vite-plugin`           | SSR and SEO, same host as the API                                            |
| Mobile          | [Expo](https://expo.dev) (expo-router, react-native-unistyles, TanStack Query), built and updated with EAS     | One codebase for iOS, Android and web                                        |
| Shared code     | A `packages/common` with zod schemas and API contracts                                                         | One source of truth for types                                                |
| i18n            | [Lingui](https://lingui.dev) with `.po` catalogs, translated by the community on [Weblate](https://weblate.org) | Standard format, contributors translate without touching code            |
| Maps            | [MapLibre](https://maplibre.org) (same API as Mapbox GL) with OpenStreetMap tiles ([OpenFreeMap](https://openfreemap.org) or [Protomaps](https://protomaps.com) PMTiles on R2) | No API key, so contributors can run maps locally |
| Auth (only when needed) | Email magic link or passkeys, sessions as JWTs signed with [`jose`](https://github.com/panva/jose) in the Worker | No auth vendor, no per-user bill                         |
| Errors          | [Sentry](https://sentry.io/for/open-source) (open source sponsored plan)                                       | Same tool on Workers, web and mobile                                         |
| Product analytics | Off by default. If a project needs it, [PostHog](https://posthog.com) free tier, cookieless, with no personal data | Privacy first                                                         |
| AI in products | Claude through Cloudflare AI Gateway, Workers AI + Vectorize for embeddings and search, a remote MCP server per project, `/llms.txt` on every site. See [ai.md](ai.md) | AI clients are first-class users, and the free tiers cover it |
| Agents | `AGENTS.md` + `CLAUDE.md` in every repo, `@claude` and automatic PR review through GitHub Actions | Agents work like any other contributor |
| CI/CD           | GitHub Actions on standard runners, pinned action SHAs, deploys on merge to `main`                             | Free for public repos                                                        |
| Dependencies and security | Dependabot, CodeQL, secret scanning with push protection, private vulnerability reporting           | Free for public repos                                                        |

## Repo layout

Every product is one repo. A repo with more than one app is a Bun monorepo:

```
apps/
  api/        Hono Worker  ->  api.<project>.<domain>
  web/        React Router Worker
  app/        Expo
packages/
  common/     zod schemas, API types, pure utils
```

A root `package.json` provides `lint`, `typecheck`, `format`, `test` and `build`, which run across all workspaces (`bun run --filter '*' <script>`). Every repo starts from [`templates/AGENTS.md`](../templates/AGENTS.md) (with `CLAUDE.md` importing it), so coding agents and humans follow the same rules. A project with data also ships `apps/mcp` or MCP routes inside `apps/api`.

## Conventions

- API routes are versioned with no `/api` prefix: `/v1/origins`.
- Name things `get*` to read and `set*` to write. No barrel `index.ts` files. Prefer plain functions over classes.
- Every new dependency has to justify itself in its PR. First check whether the platform, stdlib or an existing dependency already does the job.
- Public datasets live in the repo as JSON or CSV under `data/`, with their license next to them.

## Licensing

- **Code**: MIT.
- **Data and content** (datasets, descriptions, translations): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use [ODbL](https://opendatacommons.org/licenses/odbl/) for databases that combine OpenStreetMap data.
- Credit sources in `data/SOURCES.md`. Never import data whose license we can't redistribute.
