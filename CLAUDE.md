# Creativus Marketing Skills

Standalone Claude Code **marketplace + plugin** shipping marketing skills for any project.

Marketplace: `creativus-marketing-skills` · Plugin: `marketing-skills`.

See **[README.md](README.md)** for the full overview, install instructions, skill map, and sources.
This file (CLAUDE.md) is the internal working reference for Claude Code when editing this repo.

---

## What's here

| Path | What |
|------|------|
| `.claude-plugin/marketplace.json` | Marketplace manifest |
| `.claude-plugin/plugin.json` | Plugin manifest (declares skills, agents, mcpServers) |
| `.claude-plugin/.mcp.json` | MCP server declarations for the 4 MCP extensions |
| `skills/` | 75 skills — one folder each with a `SKILL.md` |
| `agents/` | 18 SEO sub-agents (`agents/seo-*.md`) |
| `scripts/` | Python helpers backing the SEO agents |
| `extensions/` | 8 optional tool integrations (MCP servers, API clients, CLI runners) |
| `tools/` | Marketing tools registry — CLIs, MCP catalogue, integration guides |
| `data/`, `schema/` | Shared data + schema templates used by the SEO layer |
| `licenses/` | Upstream license files for imported content |
| `requirements.txt` | Python deps for the SEO scripts/agents layer |
| `ATTRIBUTION.md` | Per-source provenance + licensing for every imported skill |

---

## Working conventions

**Editing a skill.** Modify `skills/<name>/SKILL.md`. Frontmatter shape must include `name`, `description` (trigger-rich — this is what auto-invokes the skill), and `metadata.version`. Bump the version when you ship a meaningful change.

**Adding a SEO sub-agent.** Files live in `agents/`. Reference them from the corresponding `seo-*` skill.

**Importing a skill from another repo.**
1. Copy into `skills/<name>/` with the same `SKILL.md` shape as neighbours.
2. Add an attribution footer to that `SKILL.md` linking back to the source and to `ATTRIBUTION.md`.
3. Add a row to the source's table in `ATTRIBUTION.md`. Note the upstream license.
   - **No LICENSE upstream = all rights reserved**, not covered by this repo's MIT license.
   - **MIT / permissive upstreams** must retain their license file in `licenses/`.
   - If the upstream has no license and you can't get permission, either rewrite in our own voice or don't import.

**Editing the Python SEO layer.** Use `uv` per the global rules — `uv add <pkg>`, `uv run <script>`. Do NOT invoke bare `python` or `pip`.

**Changing the plugin manifest.** Bump the version in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` whenever a change should propagate to consumers.

**Renaming a skill.** Update three places: the folder name, the frontmatter `name:` field (they must match), and any cross-references in `ATTRIBUTION.md`, other skills, or SEO agents.

---

## Skill map

Full per-stage lists are in [README.md](README.md#skill-map). High level:

- **Foundation:** product-marketing, research, customer-research, competitors, marketing-psychology
- **Strategy:** campaign, marketing-ideas, content-strategy, pricing, launch, gtm-strategy
- **Acquisition:** ads, ad-creative, aso, directory-submissions, free-tools, lead-magnets, co-marketing, webinar-planning + 19 `seo-*` skills + supporting SEO subsystem
- **Execution:** voice-extractor, de-ai-ify, social-card-gen, case-study-builder, testimonial-collector, linkedin-*, newsletter-creation-curation, last30days, youtube-summarizer, data-storytelling
- **Content:** copywriting, copy-editing, emails, cold-email, social, video, image, sms
- **Conversion:** cro, signup, paywalls, popups, ab-testing
- **Retention:** onboarding, churn-prevention, community-marketing, referrals, lifecycle-marketing
- **Revenue Ops:** revops, sales-enablement, analytics

---

## Attribution rules

Most skills in this repo were imported from other projects — see **[ATTRIBUTION.md](ATTRIBUTION.md)** for the full sources table.

When importing anything new:

1. Add a row to the source's table in `ATTRIBUTION.md`.
2. Note the upstream license.
3. Add a footer to each imported `SKILL.md` linking back to the source and to `ATTRIBUTION.md`.
4. If the upstream is unlicensed or the license is incompatible, flag it before copying — prefer rewriting or contacting the author.
