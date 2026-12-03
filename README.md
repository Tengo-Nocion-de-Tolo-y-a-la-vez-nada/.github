# .github

Org-wide docs and defaults for **Tengo Noción de Tolo y a la vez nada**.

| File | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The org's public profile page |
| [`docs/stack.md`](docs/stack.md) | The default tech stack and conventions for every project |
| [`docs/ai.md`](docs/ai.md) | AI-native conventions: agent-ready repos, MCP, llms.txt, LLM features |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Starting `AGENTS.md` for every new repo |
| [`docs/free-for-oss.md`](docs/free-for-oss.md) | The free tiers and open source programs we rely on |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Who decides what, and how money is handled |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`SECURITY.md`](SECURITY.md), [`.github/`](.github) | Defaults that apply to every repo without its own copy |
| [`docs/engineering.md`](docs/engineering.md) | Git, PRs, deploys, testing, API design, accessibility, i18n, privacy |
| [`docs/new-project.md`](docs/new-project.md) | Checklist for starting a project |
| [`plugins/tengo-nocion`](plugins/tengo-nocion) | Claude Code plugin with the org skills (`new-project`, `org-review`) |
| [`workflow-templates/`](workflow-templates) | Starter workflows (Bun CI, Claude) offered in each repo's **Actions → New workflow** |

## Org rules in your coding agent

In Claude Code:

```
/plugin install tengo-nocion --marketplace Tengo-Nocion-de-Tolo-y-a-la-vez-nada/.github
```

Other agents read each repo's `AGENTS.md`, which links back here.

To change the stack or governance, open a Discussion first (see [GOVERNANCE.md](GOVERNANCE.md#decisions)).
