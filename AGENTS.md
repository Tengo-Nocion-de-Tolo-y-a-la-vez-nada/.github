# AGENTS.md

This repo holds the org-wide defaults for **Tengo Noción de Tolo y a la vez nada**: the profile, the stack, AI conventions, governance, community health files and workflow templates. There's no code, so no build.

- Files at the root and in `.github/` are GitHub's default community health files. They apply to every org repo that doesn't have its own copy, so keep them generic.
- `profile/README.md` is public on the org page: English, plus one Spanish line.
- `workflow-templates/*.yml` each need a matching `*.properties.json`. Pin actions to a full commit SHA with a `# vX` comment.
- Changes to `docs/stack.md`, `docs/ai.md` or `GOVERNANCE.md` follow the decision process in `GOVERNANCE.md`: Discussion first.
- `plugins/` is a Claude Code marketplace (`.claude-plugin/marketplace.json`). Run `claude plugin validate .` after you change it, and bump `version` in `plugin.json` when skills change.
- Don't put secrets, personal emails or private repo links in any file. This repo is public.
- Never state a free-tier quota as a number. Link to the provider instead.
