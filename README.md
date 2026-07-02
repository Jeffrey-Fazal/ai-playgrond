# Creativus Marketing Skills

A Claude Code **marketplace + plugin** that ships marketing skills, SEO sub-agents, and optional tool integrations into any Claude Code project.

- **75 marketing skills** covering every funnel stage — foundation, strategy, acquisition, execution, content, conversion, retention, and revenue ops
- **18 SEO sub-agents** for autonomous analysis workflows
- **~50 Python helpers** backing the SEO agents (Google APIs, DataForSEO, screenshots, drift analysis, and more)
- **8 optional tool integrations** for DataForSEO, Firecrawl, Ahrefs, Bing Webmaster, SERanking, Unlighthouse, Profound, and Google Nano-Banana image generation
- A curated **marketing tools registry** (`tools/`) for AI agent discovery — CLIs, MCP servers, and integration guides

Marketplace: `creativus-marketing-skills` · Plugin: `marketing-skills`

---

## Install

In any Claude Code project:

1. Add this repo as a marketplace source via `/plugin marketplace add <path-or-url>` (or edit `.claude/settings.json`).
2. Install the `marketing-skills` plugin: `/plugin install marketing-skills`.

Once installed, all 75 skills become available as slash commands — for example `/copywriting`, `/seo-audit`, `/campaign`, `/gtm-strategy`, `/cro`.

Skills also auto-invoke based on the natural-language triggers in each skill's frontmatter, so you don't have to remember command names.

---

## Repo layout

| Path | What |
|------|------|
| `.claude-plugin/` | Marketplace + plugin manifests (`marketplace.json`, `plugin.json`, `.mcp.json`) |
| `skills/` | 75 skills, one folder each with `SKILL.md` |
| `agents/` | 18 SEO sub-agents |
| `scripts/` | Python helpers backing the SEO agents |
| `extensions/` | 8 optional tool integrations (MCP servers, CLI runners, API clients) |
| `tools/` | Marketing tools registry — CLI wrappers, MCP catalogue, integration guides |
| `data/`, `schema/` | Shared data and schema templates used by the SEO layer |
| `ATTRIBUTION.md` | Per-source provenance and licensing for imported skills |
| `licenses/` | Upstream license files for imported content |
| `requirements.txt` | Python deps for the SEO scripts/agents layer |

---

## Skill map

| Stage | Skills |
|-------|--------|
| **Foundation** | product-marketing, research, customer-research, competitors, marketing-psychology |
| **Strategy** | campaign, marketing-ideas, content-strategy, pricing, launch, gtm-strategy |
| **Acquisition** | ads, ad-creative, aso, directory-submissions, free-tools, lead-magnets, co-marketing, webinar-planning, site-architecture, programmatic-seo, schema, ai-seo, seo-audit, seo, seo-local, seo-ecommerce, seo-hreflang, seo-backlinks, seo-maps, seo-cluster, seo-sxo, seo-drift, seo-sitemap, seo-content-brief, seo-images, seo-content, seo-technical, seo-page, seo-google, seo-dataforseo, seo-flow, seo-plan |
| **Execution** | voice-extractor, de-ai-ify, social-card-gen, case-study-builder, testimonial-collector, linkedin-authority-builder, linkedin-profile-optimizer, newsletter-creation-curation, last30days, youtube-summarizer, data-storytelling |
| **Content** | copywriting, copy-editing, emails, cold-email, social, video, image, sms |
| **Conversion** | cro, signup, paywalls, popups, ab-testing |
| **Retention** | onboarding, churn-prevention, community-marketing, referrals, lifecycle-marketing |
| **Revenue Ops** | revops, sales-enablement, analytics |

Full details for every skill live in its `skills/<name>/SKILL.md`.

---

## SEO subsystem

The 19 `seo-*` skills form a deeper toolchain, sourced from [claude-seo](https://github.com/AgriciDaniel/claude-seo) (MIT):

- **`agents/`** — 18 SEO sub-agents that run autonomous analysis workflows
- **`scripts/`** — Python helpers (Google APIs, DataForSEO, screenshots, drift, etc.)
- **`data/`, `schema/`** — shared data + schema templates
- **`extensions/`** — 8 optional integrations (see below)

All skills work as **prompt guidance** without the Python layer. To run the live layer:

```bash
uv pip install -r requirements.txt
uv run playwright install
```

Then configure API keys (Google, DataForSEO, Ahrefs, etc.) — see each extension's `docs/` folder for setup.

### Optional extensions

Extensions live in `extensions/<name>/` and add either an MCP server or an API-based skill:

| Extension | Type | What it adds |
|-----------|------|--------------|
| `ahrefs` | MCP | Backlink and keyword data via Ahrefs API |
| `banana` | MCP | Nano-Banana / Imagen image generation for SEO |
| `dataforseo` | MCP | Keyword research, SERP data, competitor analysis |
| `firecrawl` | MCP | Site crawling, structured content extraction |
| `bing-webmaster` | Python + IndexNow | Bing indexing and IndexNow submission |
| `profound` | REST API | AI search visibility (LLM-mentions monitoring) |
| `seranking` | REST API | Rank tracking and keyword monitoring |
| `unlighthouse` | CLI | Full-site Lighthouse audits via `npx unlighthouse-cli` |

The 4 MCP extensions are declared in `.claude-plugin/.mcp.json` and load automatically when the plugin is installed (subject to the user's API keys / environment variables). The 4 non-MCP extensions ship as skills that call their Python helpers or REST endpoints directly.

---

## Sources and licensing

This repository is licensed **MIT**, except for skills adapted from third-party projects. Full provenance is in **[ATTRIBUTION.md](ATTRIBUTION.md)** — every imported skill has an attribution footer linking back to its source.

Sources at a glance:

| Source | Author | License | Contributed |
|--------|--------|---------|-------------|
| [marketingskills](https://github.com/coreyhaines31/marketingskills) | Corey Haines | none (all rights reserved) | ~40 core skills + methodology |
| [ai-marketing-claude-code-skills](https://github.com/BrianRWagner/ai-marketing-claude-code-skills) | Brian R. Wagner | none (all rights reserved) | 10 skills (voice, LinkedIn, case studies, …) |
| [dotfiles](https://github.com/coolasspuppy/dotfiles) | coolasspuppy / Prashant Sridharan | none (all rights reserved) | 4 skills (gtm, webinar, lifecycle, data-storytelling) |
| [claude-seo](https://github.com/AgriciDaniel/claude-seo) | AgriciDaniel | MIT | 19 `seo-*` skills + 18 agents + scripts + 8 extensions |
| Creativus Design | Creativus Design | MIT | copywriting (merged SB7 + Endless Customers + tactical refs), campaign, research |

> Skills adapted from unlicensed upstreams are used in good faith with attribution. If you are one of those authors and want a change to attribution, licensing, or removal, contact **jeffrey@creativus-design.com**.

---

## Contributing / editing

- **[CLAUDE.md](CLAUDE.md)** — full repo overview + skill map (for humans + Claude when working here)
- **[AGENTS.md](AGENTS.md)** — guide for AI assistants editing this repo (Claude, Cursor, Codex, Gemini, and others)
- **[ATTRIBUTION.md](ATTRIBUTION.md)** — per-source provenance and licensing rules for imported content

## Author

Built and maintained by [Creativus Design](https://creativus-design.com).
Contact: **jeffrey@creativus-design.com**
