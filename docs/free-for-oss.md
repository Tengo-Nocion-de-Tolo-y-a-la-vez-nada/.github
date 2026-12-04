# Free services for open source

These are the services we use or plan to use, and what they cost us: free tiers, or programs for open source projects. Quotas change, so check each provider's link before you plan around a limit. The last column says what we've done about it.

| Need                      | Service                                                                         | Free how                                                                                                      | Status          |
| ------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | --------------- |
| Code, issues, CI, packages, Pages, Discussions | GitHub Free org                                            | Free for public repos (Actions minutes on standard runners included)                                          | ✅ in use        |
| Security scanning         | Dependabot, CodeQL, secret scanning, private vulnerability reporting           | Free for public repos                                                                                         | ✅ Org "OSS default" config, applied to all public repos |
| Workers, Pages, R2, KV, D1, DNS | [Cloudflare](https://workers.cloudflare.com)                              | Generous free tier. For bigger needs, [Project Alexandria](https://www.cloudflare.com/lp/project-alexandria) gives open source projects credits and upgraded plans (requires an OSS license and non-profit operation) | Free tier |
| Postgres                  | [Neon](https://neon.com/pricing)                                               | Free plan                                                                                                     | Free tier       |
| Error tracking            | [Sentry for open source](https://sentry.io/for/open-source)                    | Sponsored plan for projects under a permissive license                                                        | Apply           |
| Mobile builds and OTA updates | [Expo EAS](https://expo.dev/pricing)                                       | Free plan with a monthly quota of low-priority builds, plus EAS Update. No separate open source program found | Free tier       |
| Translations              | [Weblate](https://weblate.org/hosting/) (libre hosting)                        | Free hosting for libre projects, on request. Crowdin also has an open source plan | Apply when the first app has copy |
| Shared secrets            | [1Password for Open Source](https://github.com/1Password/for-open-source)      | Free Teams account for eligible projects                                                                      | Apply           |
| Maps                      | MapLibre with OpenFreeMap or Protomaps                                         | Open source, no key                                                                                           | Use by default  |
| Product analytics         | [PostHog](https://posthog.com/pricing)                                         | Free tier                                                                                                     | Only if needed  |
| Funding and expenses      | [Open Collective](https://opencollective.com), [GitHub Sponsors](https://github.com/sponsors) | Free to create. [Open Source Collective](https://oscollective.org) takes a fee on income | Fiscal host: Open Source Collective. Apply |

## AI

| Need | Service | Free how | Status |
| --- | --- | --- | --- |
| Coding agent for maintainers, `@claude` in Actions | [Claude for Open Source](https://claude.com/open-source-max) | Claude Max for eligible maintainers, for a limited period. The bar is based on downloads and dependents, so we'll qualify once projects get adopted. Until then, use a maintainer's own plan through `CLAUDE_CODE_OAUTH_TOKEN` | Apply when eligible |
| Copilot | [GitHub Copilot](https://github.com/features/copilot/plans) | Free tier for everyone, and Copilot Pro free for maintainers of popular projects | Free tier |
| AI PR review | [CodeRabbit](https://coderabbit.ai) | Free on public repos (check the current terms) | Optional, alongside Claude review |
| Model gateway | [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) | Free | Use by default |
| Embeddings, small models, vector search | [Workers AI](https://developers.cloudflare.com/workers-ai/), [Vectorize](https://developers.cloudflare.com/vectorize/) | Free allocations | Use by default |

## Rules

- **No personal cards on org infrastructure.** Accounts belong to the org, so two maintainers can always reach them, through 1Password once we're approved.
- **No service that blocks local development.** If a provider needs a key, the repo must still run without it.
- Before you add a paid service, open a Discussion. The default answer is to find the free or self-hosted option.
