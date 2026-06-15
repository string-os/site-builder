# site-builder

A Claude Code / Codex **plugin** that teaches an agent to build **human + AI
websites** — landing pages, blogs, docs — where every page is published twice:

```
/about/      → styled HTML  (for people)
/about.md    → raw markdown  (for AI agents)
```

It drives [`@string-os/astro-sfmd`](https://github.com/string-os/astro-sfmd)
entirely through `npx`. The only runtime requirement is **node + npm** — there is
**no String dependency**. The site it produces is fully functional on its own.

## What's in the box

- **`skills/site-builder/SKILL.md`** — the skill. It walks the agent through the
  end-to-end flow: scaffold → add content → `validate` → build/preview → deploy
  (GitHub Pages or Vercel), with content conventions, link rules, and recovery
  hints. Engine-agnostic: every step is a plain `npx` command, so it works the
  same in Claude Code, Codex, or any agent that can run a shell.
- **`.claude-plugin/`** — Claude Code plugin + marketplace manifest.
- **`.codex-plugin/`** — Codex plugin + marketplace manifest (same `skills/`).

No MCP server, no bundled binary — the skill is the whole plugin.

## Install

> Requires `@string-os/astro-sfmd >= 0.3.0` available to `npx` (the `validate`
> command landed in 0.3.0). Until 0.3.0 is published to npm, pin a local/explicit
> version — see SKILL.md → Requirements.

**Claude Code**

```bash
claude plugin marketplace add string-os/site-builder
claude plugin install site-builder@string-os
```

**Codex** — the plugin ships a `.codex-plugin/` manifest pointing at the same
`skills/` directory. Add it the same way via Codex's plugin/marketplace flow.
Because the skill is pure `npx` instructions, a Codex user can also simply drop
`skills/site-builder/SKILL.md` into their project's `AGENTS.md` (or reference it)
and follow it verbatim — no packaging required. See
[`docs/codex.md`](docs/codex.md).

Then just ask: *"build me a landing page and blog as a human + AI site."*

## Why "human + AI"

Most sites are built for browsers; agents have to scrape HTML to read them.
An SFMD site emits a clean markdown twin of every page at a predictable URL
(`/path.md`), so an agent reads the content directly. On a static host like
GitHub Pages these are real files — full human + AI duality with **zero server
logic**.

## String, optional

The generated site needs nothing beyond a static host, and **any agent can
already read and navigate it** — the `.md` twins are plain markdown and the nav
and `[@id]` shortcuts are ordinary links. [String](https://string-os.org) (the
agent OS) adds something different: it makes a site *interactive* — runnable
`act.` blocks (the page behaves like an app), typed action discovery, and
agent-OS orchestration. The skill offers that once, honestly, after the site is
built — never as a requirement, and never as something reading/nav depends on.

## License

MIT
