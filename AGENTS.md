# Creativus Marketing Skills — Agent Guide

This file is for AI assistants (Claude, Cursor, Copilot, Gemini, Codex, and others) working **inside this repo**. Read this first, then read `CLAUDE.md` for the full picture and `README.md` for public-facing context.

---

## What this repo is

A standalone **Claude Code marketplace + plugin** called `marketing-skills`, distributed by the `creativus-marketing-skills` marketplace. It ships:

- **75 marketing skills** (`skills/<name>/SKILL.md`)
- **18 SEO sub-agents** (`agents/seo-*.md`)
- **~50 Python helpers** backing the SEO agents (`scripts/`)
- **8 optional tool integrations** (`extensions/`) — 4 MCP servers + 4 API/CLI-based skills
- A marketing tools registry (`tools/`) — CLIs, MCP catalogue, integration guides
- Shared data + schema templates (`data/`, `schema/`)

**This repo is plugin content only.** It has no dashboard, no `app.py`, no application runtime — a Claude Code plugin ships skills, agents, and MCP config; the runtime is Claude Code itself. Consumers install this plugin via `/plugin`.

---

## Key files

| File / Path | What it is |
|-------------|-----------|
| `README.md` | Public overview + install instructions + skill map |
| `CLAUDE.md` | Internal repo overview + working conventions |
| `ATTRIBUTION.md` | Per-source provenance + licensing for every imported skill |
| `.claude-plugin/marketplace.json` | Marketplace manifest (`creativus-marketing-skills`) |
| `.claude-plugin/plugin.json` | Plugin manifest (`marketing-skills`) — declares skills, agents, MCPs |
| `.claude-plugin/.mcp.json` | MCP server declarations for the 4 MCP extensions |
| `skills/<name>/SKILL.md` | One folder per skill; frontmatter drives slash-command discovery |
| `agents/seo-*.md` | 18 SEO sub-agents invoked by the `seo-*` skills |
| `scripts/` | Python helpers (Google APIs, DataForSEO, screenshots, drift, etc.) |
| `extensions/<name>/` | Optional integrations (MCP or API-based); see each folder's `docs/` |
| `tools/` | Marketing tools registry — `REGISTRY.md`, `clis/`, `composio/`, `integrations/` |
| `licenses/` | Upstream license files for imported content |
| `requirements.txt` | Python deps for the SEO scripts/agents layer |

---

## Working in this repo

Typical tasks:

1. **Adding or editing a skill.** Create or modify `skills/<name>/SKILL.md`. Follow the frontmatter shape used by neighbouring skills (`name`, `description`, `metadata.version`). The `description` is what Claude Code matches on to auto-invoke — keep it trigger-rich.
2. **Adding or editing a SEO sub-agent.** Files live in `agents/`. They're referenced from the corresponding `seo-*` skill.
3. **Importing a skill from another repo.** Copy into `skills/<name>/`, add an attribution footer to that `SKILL.md`, and update `ATTRIBUTION.md`. See `CLAUDE.md` for the exact rules.
4. **Touching the SEO Python layer.** `scripts/` uses `uv` per global rules (`uv add`, `uv run`). Don't invoke bare `python` / `pip`.
5. **Updating the plugin manifest.** Edit `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. Bump versions when shipping a change consumers should pick up.
6. **Adding an MCP integration.** Add a server entry to `.claude-plugin/.mcp.json`. Do NOT ship a shell installer — Claude Code's plugin system loads MCP servers from the manifest directly.

---

## Skill categories (quick map)

Full stage-by-stage list is in `README.md#skill-map`. High level:

- **Foundation:** product-marketing, research, customer-research, competitors, marketing-psychology
- **Strategy:** campaign, marketing-ideas, content-strategy, pricing, launch, gtm-strategy
- **Acquisition (incl. SEO):** ads, ad-creative, aso, directory-submissions, free-tools, lead-magnets, co-marketing, webinar-planning, `seo-*` (19 skills)
- **Execution:** voice-extractor, de-ai-ify, social-card-gen, case-study-builder, testimonial-collector, linkedin-*, newsletter-creation-curation, last30days, youtube-summarizer, data-storytelling
- **Content:** copywriting, copy-editing, emails, cold-email, social, video, image, sms
- **Conversion:** cro, signup, paywalls, popups, ab-testing
- **Retention:** onboarding, churn-prevention, community-marketing, referrals, lifecycle-marketing
- **Revenue Ops:** revops, sales-enablement, analytics, ab-testing

---

## Attribution rules (critical)

Most skills in this repo were imported from other projects — see `ATTRIBUTION.md`. When importing anything new:

1. Add a row to the source's table in `ATTRIBUTION.md`.
2. Note the upstream license. **No LICENSE = all rights reserved** and is *not* covered by this repo's MIT license. MIT/permissive upstreams must retain their license file (e.g. `licenses/claude-seo-LICENSE.txt`).
3. Add a footer to the imported `SKILL.md` linking back to the source and `ATTRIBUTION.md`.
4. If the upstream has no license or an incompatible one, flag it before copying — prefer rewriting in our own voice or contacting the author.

---

## What not to do

- Don't add runtime code (`app.py`, dashboards, web servers, state directories). This is a plugin content repo — behaviour lives inside skills and agents, not standalone processes.
- Don't ship extension `install.sh` / `install.ps1` scripts. Plugins declare MCP servers via `.claude-plugin/.mcp.json`, not shell installers.
- Don't import skills without updating `ATTRIBUTION.md`.
- Don't use `pip` or bare `python` — use `uv add` / `uv run` (see global `CLAUDE.md`).
- Don't change a skill's `name:` frontmatter without also renaming the folder and updating cross-references (marketplace listing, `ATTRIBUTION.md`, SEO agent references).
