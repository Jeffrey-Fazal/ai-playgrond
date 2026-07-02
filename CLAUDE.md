# Creativus Marketing Skills

A Claude Code **marketplace + plugin** that ships marketing skills for any project. **71 skills** across every funnel stage, **18 SEO sub-agents**, **50 Python helpers** backing the SEO agents, and **8 optional MCP tool integrations**.

Distributed via `.claude-plugin/marketplace.json` (marketplace name: `creativus-marketing-skills`, plugin name: `marketing-skills`).

The companion **Marketing OS** app (dashboard, `.agents/` context layer, campaign tracking) lives in a separate repo and installs this plugin as a consumer.

---

## Repo layout

| Path | What |
|------|------|
| `.claude-plugin/` | Marketplace + plugin manifests |
| `skills/` | 71 skills, one folder each with `SKILL.md` |
| `agents/` | 18 SEO sub-agents |
| `scripts/` | 50 Python helpers backing the SEO agents |
| `extensions/` | 8 optional MCP / tool integrations |
| `tools/` | Marketing tools registry for AI agent discovery |
| `data/`, `schema/` | Shared data and schema templates |
| `ATTRIBUTION.md` | Per-source provenance + licensing for imported skills |
| `licenses/` | Upstream license files for imported content |
| `requirements.txt` | Python deps for the SEO scripts/agents layer |

---

## Installing this plugin

In any Claude Code project, add this repo as a marketplace source (via `/plugin` or settings), then install the `marketing-skills` plugin.

---

## Skill map (quick reference)

| Stage | Skills |
|-------|--------|
| Foundation | product-marketing, research, storybrand-sb7, customer-research, competitors, competitor-profiling, marketing-psychology |
| Strategy | campaign, marketing-ideas, content-strategy, endless-customers, pricing, launch, gtm-strategy |
| Acquisition | seo-audit, ai-seo, site-architecture, programmatic-seo, schema, ads, ad-creative, aso, directory-submissions, free-tools, lead-magnets, co-marketing, webinar-planning, seo-local, seo-ecommerce, seo-hreflang, seo-backlinks, seo-maps, seo-cluster, seo-sxo, seo-drift, seo-sitemap, seo-content-brief, seo-images |
| Execution | voice-extractor, de-ai-ify, social-card-gen, case-study-builder, testimonial-collector, linkedin-authority-builder, linkedin-profile-optimizer, newsletter-creation-curation, last30days, youtube-summarizer, data-storytelling |
| Content | copywriting, story-trust-copy, copy-editing, emails, cold-email, social, video, image, sms |
| Conversion | cro, signup, paywalls, popups, ab-testing |
| Retention | onboarding, churn-prevention, community-marketing, referrals, lifecycle-marketing |
| Revenue Ops | revops, sales-enablement, analytics, ab-testing |

---

## SEO subsystem (from claude-seo)

The 11 `seo-*` skills ship with a deeper toolchain imported from
[claude-seo](https://github.com/AgriciDaniel/claude-seo) (MIT):

- `agents/` — 18 SEO sub-agents (autonomous analysis workflows)
- `scripts/` — 50 Python helpers (Google APIs, DataForSEO, screenshots, drift, etc.)
- `data/`, `schema/` — shared data and schema templates
- `extensions/` — 8 optional MCP / tool integrations (DataForSEO, Firecrawl, Ahrefs, …)

To use the Python layer: `pip install -r requirements.txt` (plus `playwright install`)
and configure the relevant API keys. To use an MCP extension, run its installer
(`extensions/<name>/install.sh` or `.ps1`). The skills work as guidance without
any of this; only the agents/scripts/MCP need it to run live.

---

## Importing skills from other repos

When pulling skills, content, or ideas from any external repository, **always record the source in [ATTRIBUTION.md](ATTRIBUTION.md)**:

1. Add a row to that source's table in `ATTRIBUTION.md` (skill name + source path).
2. Note the source repo, author, and its license status (especially if it has **no LICENSE** — that means all rights reserved and is **not** covered by this repo's MIT license; MIT/permissive upstreams must keep their license, e.g. `licenses/claude-seo-LICENSE.txt`).
3. Add an attribution footer to each imported `SKILL.md` linking back to the source and to `ATTRIBUTION.md`.
4. If the upstream has no license or an incompatible one, flag it before copying — prefer rewriting in our own voice or contacting the author.
