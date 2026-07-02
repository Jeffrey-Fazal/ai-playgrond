# Attribution & Third-Party Notices

This repository (Creativus Marketing Skills) is licensed MIT, **except** for the
skills listed below, which were adapted from third-party projects. Those skills
are **not** covered by this repository's MIT license — see each source's
licensing status.

> [!IMPORTANT]
> Licensing varies by source (see each section). Some upstreams published **no
> LICENSE** (default copyright — all rights reserved); others are **MIT** and are
> used under those terms. The non-licensed skills are included in good faith with
> attribution. If you are an author and want a change to attribution, licensing,
> or removal, contact jeffrey@creativus-design.com.

## Sources at a glance

| Source | Author | License at import | Contributed |
|--------|--------|-------------------|-------------|
| [marketingskills](https://github.com/coreyhaines31/marketingskills) | Corey Haines | none (all rights reserved) | ~40 core skills + methodology (foundation) |
| [ai-marketing-claude-code-skills](https://github.com/BrianRWagner/ai-marketing-claude-code-skills) | Brian R. Wagner | none (all rights reserved) | 10 skills (voice, LinkedIn, case studies, …) |
| [dotfiles](https://github.com/coolasspuppy/dotfiles) | coolasspuppy / Prashant Sridharan | none (all rights reserved) | 4 skills (gtm, webinar, lifecycle, data-storytelling) |
| [claude-seo](https://github.com/AgriciDaniel/claude-seo) | AgriciDaniel | **MIT** | 11 `seo-*` skills + 18 agents + scripts + 8 MCP extensions |
| Creativus Design | Creativus Design | **MIT** | StoryBrand SB7, Endless Customers, story-trust-copy, methodology, dashboard |

---

## Source: marketingskills (foundational)

- **Repo:** https://github.com/coreyhaines31/marketingskills
- **Author:** [Corey Haines](https://corey.co)
- **License at import:** none (all rights reserved)
- **Note:** This is the upstream foundation of this repository — it provided the
  skill structure, the marketing methodology, and the full set of core skills
  that Creativus Design extends.

All skills below originate from this source:

| Skill | Source path |
|-------|-------------|
| ab-testing | `ab-testing/` |
| ad-creative | `ad-creative/` |
| ads | `ads/` |
| ai-seo | `ai-seo/` |
| analytics | `analytics/` |
| aso | `aso/` |
| churn-prevention | `churn-prevention/` |
| co-marketing | `co-marketing/` |
| cold-email | `cold-email/` |
| community-marketing | `community-marketing/` |
| competitor-profiling | `competitor-profiling/` |
| competitors | `competitors/` |
| content-strategy | `content-strategy/` |
| copy-editing | `copy-editing/` |
| copywriting | `copywriting/` |
| cro | `cro/` |
| customer-research | `customer-research/` |
| directory-submissions | `directory-submissions/` |
| emails | `emails/` |
| free-tools | `free-tools/` |
| image | `image/` |
| launch | `launch/` |
| lead-magnets | `lead-magnets/` |
| marketing-ideas | `marketing-ideas/` |
| marketing-psychology | `marketing-psychology/` |
| onboarding | `onboarding/` |
| paywalls | `paywalls/` |
| popups | `popups/` |
| pricing | `pricing/` |
| product-marketing | `product-marketing/` |
| programmatic-seo | `programmatic-seo/` |
| referrals | `referrals/` |
| revops | `revops/` |
| sales-enablement | `sales-enablement/` |
| schema | `schema/` |
| seo-audit | `seo-audit/` |
| signup | `signup/` |
| site-architecture | `site-architecture/` |
| sms | `sms/` |
| social | `social/` |
| video | `video/` |

---

## Source: ai-marketing-claude-code-skills

- **Repo:** https://github.com/BrianRWagner/ai-marketing-claude-code-skills
- **Author:** Brian R. Wagner
- **License at import:** none (all rights reserved)

| Skill | Source path |
|-------|-------------|
| case-study-builder | `case-study-builder/` |
| de-ai-ify | `de-ai-ify/` |
| last30days | `last30days/` |
| linkedin-authority-builder | `linkedin-authority-builder/` |
| linkedin-profile-optimizer | `linkedin-profile-optimizer/` |
| newsletter-creation-curation | `newsletter-creation-curation/` |
| social-card-gen | `social-card-gen/` |
| testimonial-collector | `testimonial-collector/` |
| voice-extractor | `voice-extractor/` |
| youtube-summarizer | `youtube-summarizer/` |

---

## Source: dotfiles

- **Repo:** https://github.com/coolasspuppy/dotfiles (via-source)
- **License at import:** none (all rights reserved)
- **Note:** Several skills here were authored by **Prashant Sridharan** ("Picks
  and Shovels") and re-hosted in the dotfiles repo. Original authorship is
  credited per skill below and in each skill's `metadata`/footer.

| Skill | Source path | Original author |
|-------|-------------|-----------------|
| webinar-planning | `claude/skills/webinar-planning/` | Prashant Sridharan |
| gtm-strategy | `claude/skills/gtm-strategy/` | Prashant Sridharan |
| lifecycle-marketing | `claude/skills/lifecycle-marketing/` | Prashant Sridharan |
| data-storytelling | `claude/skills/data-storytelling/` | coolasspuppy (no author declared) |

---

## Source: claude-seo

- **Repo:** https://github.com/AgriciDaniel/claude-seo
- **Author:** AgriciDaniel
- **License at import:** **MIT** — see [`licenses/claude-seo-LICENSE.txt`](licenses/claude-seo-LICENSE.txt) (© 2026 agricidaniel). These files are used under the MIT license, not all-rights-reserved.
- **Scope:** 11 new SEO sub-skills (the overlapping ones were skipped to keep our own seo-audit / ai-seo / schema / programmatic-seo), plus the full supporting layer: 18 sub-agents (`agents/`), the Python tooling (`scripts/`, `data/`, `schema/`, `pdf/`), and 8 optional tool extensions (`extensions/`).
- **Note:** The Python layer requires `pip install -r requirements.txt` (+ Playwright) and API keys to actually run. A few agents reference SEO skills we did not import (e.g. `seo-technical`, `seo-schema`); those are self-contained via scripts but may name-reference skills not present here.

| Skill | Source path |
|-------|-------------|
| seo-local | `skills/seo-local/` |
| seo-ecommerce | `skills/seo-ecommerce/` |
| seo-hreflang | `skills/seo-hreflang/` |
| seo-backlinks | `skills/seo-backlinks/` |
| seo-maps | `skills/seo-maps/` |
| seo-cluster | `skills/seo-cluster/` |
| seo-sxo | `skills/seo-sxo/` |
| seo-drift | `skills/seo-drift/` |
| seo-sitemap | `skills/seo-sitemap/` |
| seo-content-brief | `skills/seo-content-brief/` |
| seo-images | `skills/seo-images/` |

Also imported: `agents/` (18 SEO sub-agents), `scripts/` (50 Python helpers), `data/`, `schema/`, `pdf/`, `extensions/` (8 integrations), `requirements.txt`.

---

## Original to this repository

The following skills (and the 7-layer methodology map) were authored by
**[Creativus Design](https://creativus-design.com)** and are covered by this
repository's MIT license:

| Skill | Notes |
|-------|-------|
| storybrand-sb7 | Brand narrative using Donald Miller's SB7 BrandScript framework |
| endless-customers | Content + sales trust system (Big 5, video library, assignment selling) |
| story-trust-copy | Fuses StoryBrand SB7 + Endless Customers into a conversion-copy workflow |

---

The MIT license in this repo applies only to the skills authored by Creativus Design.
