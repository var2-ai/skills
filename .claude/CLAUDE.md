# CLAUDE.md — var2-ai/skills

Guidance for agents/contributors working **in this repository** (the published
skills package). This is not the VAR2 product repo.

## What this repo is

A distributable set of agent skills for the VAR2.ai **MCP server**. It contains
only Markdown skills + packaging. There is **no application code, no secrets,
no VAR2 internals** here, and there must never be.

## Hard rules

- **No internals.** Never document VAR2's server implementation, edge
  functions, database schema, environment variables, or private endpoints.
  Write only against the public MCP tool contract a customer can see.
- **No secrets.** Never commit API keys. Examples use placeholders like
  `<YOUR_VAK_KEY>`.
- **Self-contained skills.** No `../` parent-directory references in `SKILL.md`
  or `references/`. A skill must work after being copied alone into an agent's
  skills directory.
- **Live truth over hardcoded data.** Model IDs, capabilities, and pricing are
  read at runtime from `var2_list_models` / `var2_estimate_cost`. Reference
  docs are *selection guidance*, not a frozen mirror of the live catalog.

## Layout

```
skills/var2-generate/SKILL.md     # the core skill entrypoint (frontmatter required)
skills/var2-generate/references/  # supporting docs, all linked from SKILL.md
skills/<name>/SKILL.md            # additional skills (routing, music video, orchestrator, ad craft)
.claude-plugin/                   # Claude plugin + marketplace manifests
.cursor-plugin/plugin.json        # Cursor / Grok Bot manifest (uses mcp.json)
.codex-plugin/plugin.json         # Codex / ChatGPT manifest (uses .mcp.json, .app.json)
.mcp.json, mcp.json               # the one remote connector; must stay identical
assets/logo.png                   # listing icon
VERSION                           # single source of truth for the version
setup                             # clone+symlink installer
scripts/validate_skills.py        # the CI checks, runnable locally
.github/workflows/validate-skills.yml
```

## Versioning

`VERSION` is authoritative. On any change to a skill or the manifests, bump
`VERSION` and keep these in sync (CI enforces it):

- every `SKILL.md` frontmatter `version` (all skills share the package version)
- `.claude-plugin/plugin.json` `version`
- `.claude-plugin/marketplace.json` `plugins[0].version`
- `.cursor-plugin/plugin.json` and `.codex-plugin/plugin.json` `version`
- the `routing` skill body mirrors the server's routing instructions; refresh
  it from the server rather than editing rules here

## Frontmatter contract (CI-enforced)

`SKILL.md` frontmatter must include `name` (== directory name), non-empty
`version` and `description` (≤1024 chars). The `description` must contain a
`Use when` trigger phrase and a `NOT for` boundary so the host routes the skill
correctly.

## References contract (CI-enforced)

Every `references/*.md` file must be linked from `SKILL.md`, and every
`references/...` link in `SKILL.md` must resolve. No orphans, no dead links.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the change checklist.
