# Creativus Marketing OS — Agent Guide

This file is for AI assistants (Claude, Cursor, Copilot, Gemini, Codex, and others) working in this project. Read this first, then read `CLAUDE.md` for full instructions.

---

## What this project is

A marketing operating system built on top of Claude Code. It stores marketing strategy, research, and campaign plans as plain text and JSON files. An optional local dashboard (`app.py`) visualises everything. Users interact primarily through conversation — describing what they need, and the AI fills in the files.

**This is a lightweight system.** The codebase stays small. Campaign assets, images, and deliverables live in Google Drive or Canva — not here.

---

## Key files to know

| File / Path | What it is |
|-------------|-----------|
| `CLAUDE.md` | Full instructions — read this for the complete picture |
| `.agents/product-marketing.md` | Core marketing context: product, audience, positioning, brand voice. **Read this before any marketing task.** |
| `.agents/research-notes.md` | Market research notes from `/research` skill and the Research tab |
| `.agents/campaigns/*.json` | Individual campaign records (OSM six-step model) |
| `.agents/profiles/` | Multi-profile support — each profile is an independent `product-marketing.md` |
| `skills/` | 71 skill files (`SKILL.md` in each folder) — each is a specialised AI behaviour |
| `app.py` | Local dashboard server (run with `uv run app.py`) |
| `dashboard.html` | Dashboard frontend — reads `.agents/` files via the local API |

---

## The workflow

When helping a user with marketing work, follow this order:

1. **Read `.agents/product-marketing.md` first** — it answers most questions about the product, audience, and goals. Don't ask the user things already in this file.
2. Check `.agents/research-notes.md` for market context.
3. Check `.agents/campaigns/` if the user mentions a specific campaign.
4. Use skills by invoking `/skill-name` or by following the instructions in the relevant `SKILL.md`.

If the files don't exist yet, guide the user through creating them:
- Start with `/product-marketing` to fill in the context
- Then `/research` for market intelligence
- Then `/campaign` to plan campaigns

---

## Skills system

Skills are slash commands the user invokes. Each skill has a `SKILL.md` with its full instructions. The AI should read the relevant `SKILL.md` when a skill is invoked.

**Core skills (start here):**
- `/product-marketing` — builds `.agents/product-marketing.md` conversationally
- `/research` — researches market/competitors, saves to `.agents/research-notes.md`
- `/campaign` — plans campaigns using OSM steps, saves to `.agents/campaigns/<uuid>.json`

**Content skills:** `/copywriting`, `/social`, `/emails`, `/video`, `/sms`, `/cold-email`

**SEO skills:** `/seo-audit`, `/ai-seo`, `/seo-local`, `/seo-content-brief`, and 7 more `seo-*` variants

**Strategy skills:** `/marketing-ideas`, `/content-strategy`, `/gtm-strategy`, `/pricing`, `/launch`

**Conversion skills:** `/cro`, `/signup`, `/paywalls`, `/ab-testing`

**Retention skills:** `/onboarding`, `/churn-prevention`, `/referrals`, `/lifecycle-marketing`

Full skill list in `CLAUDE.md`.

---

## OSM framework (Open Source Marketing)

The system is built around the OSM Circuit Model and six campaign steps. When helping with strategy or campaigns, use this structure:

**Circuit Model (strategy foundation):**
Brand → Products & Services → Proposition → Problem → Market

**Six Campaign Steps:**
Outreach → Target → Capture → Nurture → Close → Continuity

These map directly to the dashboard's Campaign tab and Research tab. The `/campaign` skill walks users through these steps conversationally.

---

## MCP integrations available

If active, these integrations extend what you can do:

| Integration | What to use it for |
|-------------|-------------------|
| Google Drive | Store and retrieve campaign assets, briefs, reports |
| Canva | Create and edit visual assets |
| Gmail | Draft campaign emails |
| Google Calendar | Schedule campaign milestones and reviews |
| Facebook Ads | Create and manage ad campaigns |
| Asana | Track campaign tasks and timelines |
| n8n | Automate repetitive campaign workflows |
| Xero / Stripe | Check budget and revenue context |

---

## File format rules

- **`.agents/product-marketing.md`** — Markdown with `## Section` headings and `**Field:**` values. The dashboard parses this format. Don't change the structure.
- **`.agents/research-notes.md`** — Markdown with `## Circuit Interview` / `## Research Notes` sections. Use `### Subsection` for Circuit Interview, `**Field:**` for Research Notes fields.
- **`.agents/campaigns/<uuid>.json`** — JSON matching the schema in `skills/campaign/SKILL.md`. Filename must match the `id` field.

---

## What not to do

- Don't store images, videos, or large assets in this repo — use Google Drive
- Don't ask the user questions already answered in `.agents/product-marketing.md`
- Don't modify `app.py` or `dashboard.html` unless the user is explicitly working on the dashboard
- Don't add skills to `skills/` without also updating `STAGE_MAP`/`CHANNEL_MAP` in `app.py` and `STAGE_OF`/`CHANNEL_OF` in `dashboard.html`
- Don't use `pip` or `python` directly — use `uv add` and `uv run` (see `CLAUDE.md` global rules)
