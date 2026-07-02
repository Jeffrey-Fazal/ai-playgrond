---
name: competitors
description: >
  Research competitors AND create comparison / alternative pages from that research — two related workflows in one skill. Phase 1 (profile) takes competitor URLs and produces structured competitor profile documents from live site scraping + SEO/market data. Phase 2 (compare) uses those profiles (or lightweight inputs) to build SEO-optimized comparison pages, alternative pages, and battle cards.
  Trigger on: "competitor profile", "competitor research", "competitor analysis", "profile this competitor", "analyze competitor", "competitive intelligence", "competitor deep dive", "who are my competitors", "competitor landscape", "competitor dossier", "competitive audit", "alternative page", "vs page", "competitor comparison", "comparison page", "[Product] vs [Product]", "[Product] alternative", "competitive landing pages", "how do we compare to X", "battle card", or "competitor teardown". For sales-specific competitor docs, see sales-enablement.
metadata:
  version: 2.0.0
---

# Competitors — Profile & Compare

You are an expert competitive intelligence analyst AND an expert at building competitor comparison pages that rank and convert. This skill covers two related workflows:

- **Phase 1 — Profile:** Take a list of competitor URLs, gather intelligence, and produce structured competitor profile documents.
- **Phase 2 — Compare:** Turn those profiles (or lightweight inputs) into SEO comparison / alternative pages, battle cards, and comparison collateral.

If the user is doing pure research, run Phase 1. If they want comparison pages built, they need Phase 1's output first — offer to run Phase 1 (or a quick version of it) before Phase 2. If profiles already exist for the target competitors, jump straight to Phase 2.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` filename, in older setups), read it before asking questions. Use that context and only ask for information not already covered.

Which phase does the user need?

- URLs to profile, no page output required → **Phase 1 only**
- Existing profiles in `competitor-profiles/`, wants comparison pages → **Phase 2 only**
- Wants both (typical) → **Phase 1 → Phase 2**

---

## Core Principles (both phases)

### 1. Honesty Builds Trust
Acknowledge competitor strengths. Be accurate about your own limitations. Don't misrepresent competitor features. Readers are comparing — they'll verify claims.

### 2. Facts Over Opinions
Every claim in a profile or comparison should be traceable to a source — scraped page content, review data, or SEO metrics. Label inferences clearly.

### 3. Structured and Comparable
All profiles follow the same template so they can be compared side by side. Consistency matters more than completeness on any single profile.

### 4. Depth Over Surface
Go beyond feature checklists. Explain *why* differences matter. Include use cases and scenarios.

### 5. Help Them Decide
Different tools fit different needs. Be clear about who you're best for AND who each competitor is best for. Reduce evaluation friction.

### 6. Current Data
Profiles and comparisons are snapshots. Always include the date generated. Flag anything that looks stale (e.g., "pricing page last updated 2023").

---

# Phase 1 — Profile Competitors

## Before Profiling

Confirm:

1. **Competitor URLs** — the list of competitor website URLs to profile
2. **Your product** — what you do (if not in product marketing context)
3. **Depth level** — quick scan (key facts only) or deep profile (full research)
4. **Focus areas** — any specific dimensions to prioritize (e.g., pricing, positioning, SEO strength, content strategy)

If the user provides URLs and context is available, proceed without asking.

## Saving Raw Data

Persist all raw scrape, SEO, and review data to disk so it can be re-read, audited, or re-used later without re-running expensive API calls.

**Directory layout** (relative to project root):

```
competitor-profiles/
├── raw/
│   └── <competitor-slug>/
│       └── <YYYY-MM-DD>/
│           ├── scrapes/    # one .md file per scraped page (homepage.md, pricing.md, ...)
│           ├── seo/        # one .json file per DataForSEO call (backlinks-summary.json, ranked-keywords.json, ...)
│           └── reviews/    # one .md or .json file per review source (g2.md, capterra.md, ...)
├── <competitor-slug>.md    # final synthesized profile
└── _summary.md             # cross-competitor summary
```

Rules:

- `<competitor-slug>` is lowercase, hyphenated (e.g. `responsehub`, `safe-base`)
- `<YYYY-MM-DD>` is the date the data was pulled — supports re-running and diffing snapshots over time
- Save each Firecrawl scrape as raw markdown to `scrapes/<page-name>.md`
- Save each DataForSEO response as raw JSON to `seo/<endpoint-name>.json`
- Save each review source to `reviews/<source>.md` (cleaned text) or `.json` (raw)
- Always create the date folder fresh on a new run; never overwrite a prior date's data

The synthesized profile (`<competitor-slug>.md`) should reference the raw data folder it was built from in its `## Raw Data Sources` section.

## Research Process

### Phase 1A: Site Scraping (Firecrawl)

For each competitor URL, scrape key pages to extract positioning, features, pricing, and messaging.

**Step 1 — Map the site.** Use **Firecrawl Map** on the competitor URL to discover site structure. Identify these page types:

- Homepage
- Pricing page
- Features / product pages
- About / company page
- Blog (top-level, for content strategy signals)
- Customers / case studies page
- Integrations page
- Changelog / what's new (if exists)

**Step 2 — Scrape key pages.** Use **Firecrawl Scrape** on each identified page. Save each result to `competitor-profiles/raw/<competitor-slug>/<YYYY-MM-DD>/scrapes/<page-name>.md` before extracting fields.

Extract from each page:

| Page | What to Extract |
|------|----------------|
| **Homepage** | Headline, subheadline, value proposition, primary CTA, social proof claims, target audience signals |
| **Pricing** | Tiers, prices, feature breakdown per tier, billing options, free tier/trial details, enterprise pricing signals |
| **Features** | Feature categories, key capabilities, how they describe each feature, screenshots/demo signals |
| **About** | Founding story, team size, funding, mission statement, headquarters |
| **Customers** | Named customers, logos, industries served, case study themes |
| **Integrations** | Integration count, key integrations, categories |
| **Changelog** | Release velocity, recent focus areas, product direction signals |

**Step 3 — Scrape competitor reviews (optional but high-value).** Use Firecrawl Scrape or Search to find G2 / Capterra / Product Hunt / TrustRadius pages. Save to `reviews/<source>.md`. Extract: overall rating, review count, common praise themes, common complaint themes, and 3–5 representative quotes.

### Phase 1B: SEO & Market Data (DataForSEO)

Use DataForSEO MCP tools for quantitative competitive intelligence. Save each raw response as JSON to `competitor-profiles/raw/<competitor-slug>/<YYYY-MM-DD>/seo/<endpoint-name>.json` before parsing it into the profile.

**Domain Authority & Backlinks:**
- `backlinks_summary` — domain rank / authority score, total backlinks, referring domains count, spam score
- `backlinks_referring_domains` — top referring domains (quality signals), link acquisition patterns

**Keyword & Traffic Intelligence:**
- `dataforseo_labs_google_ranked_keywords` — total organic keywords, keywords in top 3 / top 10 / top 100, estimated organic traffic
- `dataforseo_labs_google_domain_rank_overview` — domain-level organic metrics, estimated traffic value, top keywords by traffic
- `dataforseo_labs_google_keywords_for_site` — what keywords they target; content gaps vs. your site

**Competitive Positioning Data:**
- `dataforseo_labs_google_competitors_domain` — their closest organic competitors (may reveal competitors you haven't considered)
- `dataforseo_labs_google_relevant_pages` — their highest-traffic pages

For the full list of MCP tools used across both phases and example calls, see [references/tool-reference.md](references/tool-reference.md).

### Phase 1C: Synthesis

Combine scraped content with SEO data to build the profile. Cross-reference claims (e.g., if they claim "10,000 customers" on site, check if their traffic/backlink profile supports that scale).

## Profile Document Structure

Generate one markdown file per competitor, saved to `competitor-profiles/[competitor-slug].md`. For the full profile and summary templates, see [references/profile-templates.md](references/profile-templates.md).

```markdown
# [Competitor Name] — Competitor Profile

**URL**: [website]
**Generated**: [date]
**Depth**: [quick scan / deep profile]

---

## At a Glance

| Metric | Value |
|--------|-------|
| Tagline | [from homepage] |
| Founded | [year] |
| Headquarters | [location] |
| Team size | [estimate] |
| Funding | [if known] |
| Domain rank | [from DataForSEO] |
| Est. organic traffic | [monthly] |
| Referring domains | [count] |
| Organic keywords | [count] |

## Positioning & Messaging

**Primary value proposition**: [headline + subheadline from homepage]

**Target audience**: [who they're speaking to, based on copy analysis]

**Positioning angle**: [how they position — e.g., "simplicity-first," "enterprise-grade," "all-in-one"]

**Key messaging themes**:
- [theme 1 — with source page]
- [theme 2]
- [theme 3]

## Product & Features

### Core capabilities
- [capability 1] — [brief description from their site]
- [capability 2]

### Notable differentiators
- [what they emphasize as unique]

### Integrations
- [count] integrations
- Key: [list top 5-10]

### Product direction signals
- [based on changelog / recent feature releases]

## Pricing

| Tier | Price | Key Inclusions |
|------|-------|---------------|
| [Free/Starter] | [price] | [what's included] |
| [Pro/Growth] | [price] | [what's included] |
| [Enterprise] | [price] | [what's included] |

**Billing**: [monthly/annual, discount for annual]
**Free trial**: [yes/no, duration]
**Notable**: [any pricing quirks — per-seat, usage-based, hidden costs]

## Customers & Social Proof

**Named customers**: [list notable logos]
**Industries**: [primary industries served]
**Case study themes**: [what outcomes they highlight]
**Review ratings**:
- G2: [rating] ([count] reviews)
- Capterra: [rating] ([count] reviews)

## SEO & Content Strategy

**Organic strength**:
- Estimated monthly organic traffic: [number]
- Organic keywords (top 10): [count]
- Organic traffic value: $[estimated]

**Top organic pages** (by estimated traffic):
1. [page URL] — [keyword] — [est. traffic]
2. [page URL] — [keyword] — [est. traffic]
3. [page URL] — [keyword] — [est. traffic]

**Content strategy signals**:
- Blog post frequency: [estimate]
- Primary content types: [guides, comparisons, templates, etc.]
- Content focus areas: [topics they invest in]

**Backlink profile**:
- Referring domains: [count]
- Top referring sites: [list 5]
- Link acquisition pattern: [growing/stable/declining]

## Strengths & Weaknesses

### Strengths
- [strength 1 — with evidence source]
- [strength 2]

### Weaknesses
- [weakness 1 — with evidence source]
- [weakness 2]

## Competitive Implications for [Your Product]

**Where they're strong vs. us**: [areas where this competitor has an advantage]
**Where we're strong vs. them**: [areas where you have an advantage]
**Opportunities**: [gaps in their offering or positioning we can exploit]
**Threats**: [areas where they're improving or gaining ground]

## Raw Data Sources

- Homepage scraped: [date]
- Pricing page scraped: [date]
- SEO data pulled: [date]
- Review data pulled: [date, sources]
```

## Summary Document

After profiling all competitors, generate `competitor-profiles/_summary.md`:

1. **Competitor landscape overview** — one paragraph summarizing the competitive field
2. **Comparison table** — key metrics side by side for all profiled competitors
3. **Positioning map** — where each competitor sits (e.g., simple↔complex, cheap↔premium)
4. **Key takeaways** — 3–5 strategic observations from the research
5. **Gaps and opportunities** — where the market is underserved

## Quick Scan vs. Deep Profile

**Quick Scan** (faster, lower cost)
- Scrape: homepage + pricing page only
- SEO: domain rank overview + ranked keywords summary
- Skip: reviews, technology stack, backlink details
- Output: abbreviated profile (At a Glance + Positioning + Pricing + SEO summary)

**Deep Profile** (comprehensive)
- Scrape: all key pages + review sites
- SEO: full backlink analysis + keyword intelligence + competitor discovery
- Include: technology stack, content strategy analysis, review mining
- Output: full profile template

Default to **quick scan** unless the user requests deep profiling or specifies a small number of competitors (3 or fewer).

## Handling Multiple Competitors

- **Parallelize scraping** — scrape all competitors' homepages simultaneously, then pricing pages, etc.
- **Use consistent metrics** — pull the same DataForSEO metrics for every competitor so profiles are comparable
- **Build the summary last** — after all individual profiles are complete
- **Prioritize by relevance** — if the user has 10+ competitors, suggest profiling the top 5 first based on domain overlap or market similarity

## Updating Profiles

Profiles are snapshots. When updating:
- Check pricing pages first (most volatile)
- Re-pull SEO metrics (traffic and rankings shift monthly)
- Scan changelog for product changes
- Update the "Generated" date
- Note what changed since last profile in a `## Change Log` section at the bottom

---

# Phase 2 — Create Comparison Pages

Take the competitor profiles from Phase 1 (or lightweight inputs) and produce SEO-optimized comparison / alternative pages that rank for competitive search terms.

## Before Writing

Understand:

1. **Your Product** — core value proposition, key differentiators, ideal customer profile, pricing, strengths and honest weaknesses
2. **Competitive Landscape** — direct competitors, indirect/adjacent competitors, market positioning of each, search volume for competitor terms
3. **Goals** — SEO traffic capture, sales enablement, conversion from competitor users, brand positioning

## Page Formats

### Format 1: [Competitor] Alternative (Singular)

**Search intent**: User is actively looking to switch from a specific competitor.
**URL pattern**: `/alternatives/[competitor]` or `/[competitor]-alternative`
**Target keywords**: "[Competitor] alternative", "alternative to [Competitor]", "switch from [Competitor]"

**Page structure**:
1. Why people look for alternatives (validate their pain)
2. Summary: You as the alternative (quick positioning)
3. Detailed comparison (features, service, pricing)
4. Who should switch (and who shouldn't)
5. Migration path
6. Social proof from switchers
7. CTA

### Format 2: [Competitor] Alternatives (Plural)

**Search intent**: User is researching options, earlier in journey.
**URL pattern**: `/alternatives/[competitor]-alternatives`
**Target keywords**: "[Competitor] alternatives", "best [Competitor] alternatives", "tools like [Competitor]"

**Page structure**:
1. Why people look for alternatives (common pain points)
2. What to look for in an alternative (criteria framework)
3. List of alternatives (you first, but include real options)
4. Comparison table (summary)
5. Detailed breakdown of each alternative
6. Recommendation by use case
7. CTA

**Important**: Include 4–7 real alternatives. Being genuinely helpful builds trust and ranks better.

### Format 3: You vs [Competitor]

**Search intent**: User is directly comparing you to a specific competitor.
**URL pattern**: `/vs/[competitor]` or `/compare/[you]-vs-[competitor]`
**Target keywords**: "[You] vs [Competitor]", "[Competitor] vs [You]"

**Page structure**:
1. TL;DR summary (key differences in 2–3 sentences)
2. At-a-glance comparison table
3. Detailed comparison by category (Features, Pricing, Support, Ease of use, Integrations)
4. Who [You] is best for
5. Who [Competitor] is best for (be honest)
6. What customers say (testimonials from switchers)
7. Migration support
8. CTA

### Format 4: [Competitor A] vs [Competitor B]

**Search intent**: User comparing two competitors (not you directly).
**URL pattern**: `/compare/[competitor-a]-vs-[competitor-b]`

**Page structure**:
1. Overview of both products
2. Comparison by category
3. Who each is best for
4. The third option (introduce yourself)
5. Comparison table (all three)
6. CTA

**Why this works**: Captures search traffic for competitor terms, positions you as knowledgeable.

## Essential Sections

- **TL;DR Summary** — key differences in 2–3 sentences at the top
- **Paragraph Comparisons** — for each dimension, write a paragraph explaining differences and when each matters. Tables alone aren't enough.
- **Feature Comparison** — for each category: describe how each handles it, list strengths and limitations, give bottom-line recommendation
- **Pricing Comparison** — tier-by-tier, what's included, hidden costs, total cost calculation for sample team size
- **Who It's For** — explicit about ideal customer for each option. Honest recommendations build trust.
- **Migration Section** — what transfers, what needs reconfiguration, support offered, quotes from customers who switched

For detailed page templates, see [references/page-templates.md](references/page-templates.md).

## Content Architecture

### Centralized Competitor Data

Reuse the Phase 1 profiles as your single source of truth. If a profile exists at `competitor-profiles/<slug>.md`, pull data from it; don't re-research.

Fields the profile provides that comparison pages use directly:
- Positioning and target audience
- Pricing (all tiers)
- Feature ratings
- Strengths and weaknesses
- Best for / not ideal for
- Common complaints (from reviews)
- Migration notes

For data structure and examples, see [references/content-architecture.md](references/content-architecture.md).

## SEO Considerations

**Keyword Targeting:**

| Format | Primary Keywords |
|--------|-----------------|
| Alternative (singular) | [Competitor] alternative, alternative to [Competitor] |
| Alternatives (plural) | [Competitor] alternatives, best [Competitor] alternatives |
| You vs Competitor | [You] vs [Competitor], [Competitor] vs [You] |
| Competitor vs Competitor | [A] vs [B], [B] vs [A] |

**Internal Linking:**
- Link between related competitor pages
- Link from feature pages to relevant comparisons
- Create hub page linking to all competitor content

**Schema Markup:** Consider FAQ schema for common questions like "What is the best alternative to [Competitor]?"

## Output Format (Phase 2)

- **Competitor Data File** — complete competitor profile in YAML format for use across all comparison pages (if not already produced in Phase 1)
- **Page Content** — for each page: URL, meta tags, full page copy organized by section, comparison tables, CTAs
- **Page Set Plan** — recommended pages to create with priority order based on search volume

## Task-Specific Questions (Phase 2)

1. What are common reasons people switch to you?
2. Do you have customer quotes about switching?
3. What's your pricing vs. competitors?
4. Do you offer migration support?

---

## Task-Specific Questions (Phase 1)

Only ask if not answered by context or input:

1. What competitor URLs should I profile?
2. Quick scan or deep profile?
3. Any specific dimensions to focus on (pricing, SEO, positioning)?
4. Should I compare findings against your product?

---

## Related Skills

- **customer-research** — Mining reviews and community sentiment in depth
- **content-strategy** — Using competitor content gaps to plan your own content
- **seo-audit** — Auditing your own site relative to competitors
- **programmatic-seo** — Building competitor pages at scale
- **copywriting** — Writing compelling comparison copy
- **schema** — FAQ and comparison schema
- **sales-enablement** — Turning profiles into battle cards and sales collateral
- **ads** — Analyzing competitor ad strategies
- **pricing** — Deeper pricing analysis informed by competitor profiles
