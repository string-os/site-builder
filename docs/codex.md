# Codex distribution

This plugin targets **Claude Code and Codex** from one source. The skill itself
is engine-agnostic — every step in `skills/site-builder/SKILL.md` is a plain
`npx @string-os/astro-sfmd …` command plus markdown edits, so any agent that can
run a shell can follow it. Only the *packaging* differs per host.

## What Codex's plugin format looks like (as of Codex 0.139.0)

Codex uses a sibling manifest directory, **`.codex-plugin/`**, mirroring Claude
Code's `.claude-plugin/`. Observed shape (from the `string` plugin and OpenAI's
own marketplace plugins):

- **`.codex-plugin/plugin.json`** — same core fields as the Claude manifest
  (`name`, `version`, `description`, `author`, `repository`, `license`,
  `keywords`) plus a few Codex-specific ones:
  - `"skills": "./skills/"` — points at the skills directory (Claude Code
    auto-discovers `skills/`; Codex wants it declared).
  - `"mcpServers": "./.mcp.json"` — only if the plugin ships an MCP server. **We
    don't** (zero String dependency), so this key is omitted.
  - `"apps": "./.app.json"` — for Codex "apps"; not used here.
  - `"interface": { … }` — store-style display metadata: `displayName`,
    `shortDescription`, `longDescription`, `developerName`, `category`,
    `capabilities`, `defaultPrompt`, `websiteURL`, `brandColor`, optional icons.
- **`.codex-plugin/marketplace.json`** — same as the Claude marketplace manifest,
  except each plugin's `source` is an object: `{ "source": "local", "path": "./" }`
  rather than a bare `"./"` string.

Both are provided in this repo, so the plugin is installable from either host
with no forking of the skill.

## Cheapest path for a Codex user (no packaging)

Because the skill is pure instructions, a Codex user does not strictly need the
plugin machinery. They can:

1. Copy `skills/site-builder/SKILL.md` into their project, or
2. Reference it from `AGENTS.md`, e.g.:

   ```markdown
   ## Building a website
   When asked to build a website, follow skills/site-builder/SKILL.md:
   scaffold with `npx @string-os/astro-sfmd@latest new <dir> --github-pages`,
   keep content as markdown under content/, run `validate`, then build/deploy.
   ```

The `npx` flow then works identically. The `.codex-plugin/` manifest is the
nicer, discoverable path; the `AGENTS.md` drop-in is the zero-setup fallback.

## Not over-built

We deliberately did **not** add Codex `apps`, MCP servers, or custom binaries —
the skill needs none of them. If a future need appears, extend the shared engine
(`@string-os/astro-sfmd`) so both the plugin and the String app benefit, rather
than adding host-specific logic here.
