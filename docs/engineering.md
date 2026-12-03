# Engineering practices

These apply to every repo, on top of [stack.md](stack.md) and [ai.md](ai.md). Agents follow them through each repo's `AGENTS.md` and the [org plugin](../plugins/tengo-nocion).

## Git and pull requests

- `main` is always deployable and protected: changes land only through PRs, with no force pushes or deletions.
- Name branches `<type>/<short-topic>` (`feat/origin-search`, `fix/es-copy`).
- Each PR is one logical change, ideally under about 400 changed lines. Split anything bigger.
- PR titles follow [Conventional Commits](https://www.conventionalcommits.org) (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`). We squash-merge, so the PR title becomes the commit on `main`.
- PRs merge with one maintainer approval and green CI. The author merges. While we're only two, a maintainer may merge their own docs or chore PR after 24 hours with no objection.
- Link the issue in the PR body (`Closes #12`). Work longer than a day gets an issue first.
- Never commit secrets, `.env` files, personal data or production dumps. Push protection blocks most of them, and `.gitignore` covers the rest.

## Environments and deploys

| Environment | Trigger                  | Where                                    |
| ----------- | ------------------------ | ---------------------------------------- |
| Local       | `bun dev`                | Mocks and local DB, no secrets           |
| Preview     | Every PR                 | Workers preview URL + Neon branch        |
| Production  | Merge to `main`          | CD workflow; a merge is a deploy         |

- Deploys happen only through CI. Nobody runs `wrangler deploy` by hand against production except to recover from an incident, and then they say so in the PR or issue.
- Database migrations are Drizzle SQL files, reviewed in the PR and applied by CD before the new code goes live. Migrations add before they remove: add a column, ship the code, then drop the old one in a later PR.
- Mobile apps release native builds through EAS and JS-only fixes through EAS Update. Bump the native version whenever the fingerprint changes.

## Versioning and releases

- Apps and services aren't versioned by hand. The deployed version is the commit SHA, which is also sent to Sentry as the release.
- Published packages (npm libraries, datasets) use SemVer, with a changelog generated from the Conventional Commit titles.
- Datasets get dated releases (`data-2026.12`) so people can cite a fixed version.

## Secrets and accounts

- Every service account is created under the org, never under a personal account, with at least two maintainers able to access it.
- Secrets live in the provider itself (Cloudflare, GitHub Actions org or repo secrets) and in the shared password manager. Never in the repo, an issue, a chat message or a prompt.
- Each repo has a `.env.example` listing every variable, with a comment on where to get it. The app must start without any of them.

## Testing

- Test behavior, not implementation. Test pure logic (parsers, calculations, data validation) with unit tests next to the code (`foo.test.ts`).
- API routes get request-level tests against Hono's `app.request()`.
- Add end-to-end tests (Playwright) only for critical flows, at most a handful per app.
- Every bug fix comes with a test that fails without the fix.
- Every dataset is validated in CI against its JSON Schema.

## API design

- REST over Hono, versioned with no `/api` prefix (`/v1/origins`). A breaking change gets a new version, and the old one keeps working for 6 months.
- Validate requests and responses with zod schemas from `packages/common`, and generate the OpenAPI spec at `/openapi.json` from them.
- Errors are JSON in the form `{ "error": { "code": "not_found", "message": "…" } }`, with the correct HTTP status.
- Lists use cursor pagination (`?cursor=…&limit=…`, at most 100) and return `{ "data": [], "next_cursor": null }`.
- Public read endpoints are cacheable (`Cache-Control`) and rate-limited per IP. Write endpoints require auth.
- Field names are `snake_case` in JSON, and dates are ISO 8601 in UTC.

## Accessibility and UX

- Meet WCAG 2.2 AA: real labels, keyboard and screen-reader support, color contrast of at least 4.5:1, and no information given by color alone.
- Mobile first. Respect reduced motion, dynamic type and dark mode.
- Design for slow networks and cheap phones, because many producers are on rural connections. Keep pages light, make offline-tolerant flows where it matters, and don't make blocking spinners the default.

## Internationalization

- No hardcoded user-facing strings. Wrap everything with Lingui macros.
- `en` is the source locale and `es` ships in the same PR. Other languages come through Weblate.
- Format numbers, currencies, dates and units with `Intl`. Store metric units and display the user's preference.
- Coffee terms (varieties, processes, SCA vocabulary) use one shared glossary per project, so translators stay consistent.

## Privacy and data

- Collect the minimum. No tracking cookies. Analytics, if used at all, are cookieless and aggregated.
- Personal data (producers' contact details, users' emails) never goes into public datasets, logs, Sentry events or prompts. Scrub it with Sentry's `beforeSend`.
- Producer and farm data is published only with the producer's consent, and only what they agree to. Coordinates are rounded unless they opt in to exact location.
- Users can export and delete their data.

## Observability

- Sentry on every runtime (Workers, web and mobile), with the release set to the commit SHA.
- Use Workers Logs for request logs, structured as JSON, with no personal data.
- Uptime is checked from outside the platform (Sentry uptime monitors) for every public API and site.

## Code style

- TypeScript strict. Prefer inferred types and plain functions over classes. Never use `any`.
- No barrel files. Use `@/` imports inside an app.
- Name things `get*` to read and `set*` to write. Booleans read as questions (`isPublic`, `hasRoaster`).
- Comments explain *why*, never *what*. Prefer renaming over commenting.
- oxlint and `bun fmt` decide formatting, so don't argue style in reviews.
