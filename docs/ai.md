# AI-native

Agents are co-developers here, and AI clients are first-class users of what we ship. Both have to work from the first commit, not get added later.

## 1. Repos are agent-ready

- Every repo has an `AGENTS.md` (start from [`templates/AGENTS.md`](../templates/AGENTS.md)) and a `CLAUDE.md` containing `@AGENTS.md`. Codex, Copilot, Cursor and Gemini read `AGENTS.md` too, so we keep one source of truth.
- Agents need fast feedback: `bun install`, `bun dev`, lint, typecheck and test run locally with **no secrets** in under a minute where possible. A check an agent can't run is a check it will skip.
- Rules go in `AGENTS.md`, repeatable procedures in `.claude/skills/`, and must-always actions in hooks or CI. Keep `AGENTS.md` under 200 lines.
- Install the org plugin (`/plugin install tengo-nocion --marketplace Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github`) to get the org skills: `new-project` and `org-review`. Add new skills there when a procedure repeats across repos.
- `@claude` works on every issue and PR, and maintainers' PRs get an automatic review. Install the [`workflow-templates/claude.yml`](../workflow-templates/claude.yml) template from **Actions → New workflow**. It reads the org secret `CLAUDE_CODE_OAUTH_TOKEN`. Only people with write access can trigger it.

## 2. Products are AI-readable

Everything we ship can be used by people and by AI clients:

| Surface | Standard |
| --- | --- |
| API | Hono routes with zod schemas, plus a generated OpenAPI spec at `/openapi.json` |
| MCP | Any project with data or actions exposes a remote MCP server (Streamable HTTP) on Workers, with read tools first. Coffee data should be one tool call away in any AI client |
| Web | `/llms.txt` (and `/llms-full.txt` for docs), semantic HTML, and schema.org JSON-LD for places, products and organizations |
| Data | Plain JSON or CSV downloads under `data/`, with a JSON Schema and CC BY 4.0 |

## 3. LLM features inside products

- **Gateway:** route every model call through [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) (free) for caching, rate limits, logs and switching providers without code changes.
- **Models:** Claude by default, the smallest model that passes the evals (Haiku first). [Workers AI](https://developers.cloudflare.com/workers-ai/) for embeddings and cheap tasks, and [Vectorize](https://developers.cloudflare.com/vectorize/) for semantic search. Both have free allocations.
- **Local dev without keys:** when there's no key, the feature returns a deterministic mock, so contributors never need a paid account.
- **Prompts are code:** they live in the repo (`prompts/` or beside the feature), get reviewed in PRs, and each one ships with a small eval set (`*.eval.ts`) that CI can run.
- **Privacy:** no personal data goes to a model without the user's consent. Never log prompts that contain user content.
- **Cost:** every feature that calls a model has a per-user rate limit and a monthly budget alert in AI Gateway.

## 4. AI contributions

- AI-assisted PRs are welcome. The human who opens the PR is responsible for every line and must have run it.
- Maintainers can close large, low-effort AI-generated PRs that ignore `AGENTS.md`, without reviewing them line by line.
- Agents never get production credentials. Deploys happen through CD on merge.

## 5. Tools for maintainers (free for open source)

See [free-for-oss.md](free-for-oss.md#ai): Claude for Open Source, GitHub Copilot for maintainers, and CodeRabbit.
