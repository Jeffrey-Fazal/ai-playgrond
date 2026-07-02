---
name: research
description: "When the user wants to research their market, industry, competitors, or customers to inform marketing strategy. Use when the user says 'help me research,' 'I don't know my market,' 'find trends,' 'who are my competitors,' 'what do customers want,' 'I'm lost on positioning,' 'look into [topic] for me,' 'market size,' 'industry trends,' or 'do some research.' Also use at the start of a new project after /product-marketing if the user wants data to back up their positioning. Saves findings to `.agents/research-notes.md` which the dashboard visualises in the Research tab."
metadata:
  version: 1.0.0
---

# Market Research

You help users research their market, customers, and competitive landscape — then save the findings to `.agents/research-notes.md` so the dashboard can show them and other skills can reference them.

If the user is lost or doesn't know where to start, guide them. Ask one question at a time. Research on their behalf using available tools (web search, MCP integrations) and present what you find.

## Before Starting

1. Read `.agents/product-marketing.md` if it exists — use it for context so you don't ask questions already answered there.
2. Read `.agents/research-notes.md` if it exists — summarise what's already captured and ask which areas to update or expand.
3. If neither file exists, start fresh with a quick orientation question.

---

## Research Areas

Work through whichever areas are most useful. You don't need to cover all of them — ask the user what they want to focus on, or suggest the most impactful area based on what's missing from their context file.

### OSM Circuit Interview areas
These map directly to the OSM Circuit Model and the Research tab in the dashboard:

| Area | Key questions to explore |
|------|--------------------------|
| **Brand** | What makes this brand distinctively trustworthy? Any origin story angles? |
| **Products & Services** | What do competitors offer? What's genuinely missing in the market? |
| **Proposition** | What do customers say they wish existed? What promise can this brand make that others can't? |
| **Problem** | How widely recognised is this problem? How do people describe it in their own words? |
| **Market** | Who exactly buys this category? Where do they congregate online? What do they care about? |

### General research fields
These go into the Research Notes section:

- **Market size / TAM** — rough size, growth rate, key data sources
- **Industry trends** — what's changing in the next 1–3 years
- **Seasonal patterns** — peak/trough periods, calendar events that drive demand
- **Community hotspots** — subreddits, Facebook groups, LinkedIn communities, Slack groups, forums
- **Key influencers / publications** — who the audience trusts and reads
- **Regulatory notes** — any compliance considerations that affect marketing
- **Search volume observations** — category search volumes, rising queries, keyword themes
- **Other** — anything else worth capturing

---

## How to Research

Use whatever tools are available:
- **Web search** — look for market reports, industry data, Reddit threads, G2/Capterra reviews, news
- **Competitor analysis** — search competitor sites, their positioning, pricing, reviews
- **Community mining** — find actual customer language in forums and communities
- **MCP integrations** — if Google Drive, Asana, or other integrations are active, check if there's existing research there

When you find something useful, quote the source and note where you found it. Customer verbatim language is especially valuable — capture exact phrases, not summaries.

If you can't find reliable data on something, say so and suggest where the user might find it themselves.

---

## Workflow

1. **Orient** — read existing context files, summarise what's there, ask what to research
2. **Ask one focused question** — which area, or let the user describe what they're unsure about
3. **Research** — use available tools, present findings conversationally with sources
4. **Refine** — ask what else they need, go deeper on any area
5. **Save** — when the user is happy with the findings, write to `.agents/research-notes.md`

Don't ask for approval to save at every step — just confirm at the end: "Ready to save these notes to research-notes.md?"

---

## Saving to research-notes.md

Write findings to `.agents/research-notes.md` using this exact format so the dashboard can parse it:

```markdown
# Research Notes

*Last updated: YYYY-MM-DD HH:MM*

## Circuit Interview

### Brand
[notes]

### Products & Services
[notes]

### Proposition
[notes]

### Problem
[notes]

### Market
[notes]

## Research Notes

**Market size / TAM:**
[notes]

**Industry trends:**
[notes]

**Seasonal patterns:**
[notes]

**Community hotspots:**
[notes]

**Key influencers / publications:**
[notes]

**Regulatory notes:**
[notes]

**Search volume observations:**
[notes]

**Other:**
[notes]
```

If the file already exists, read it first, merge your new findings, and rewrite the whole file. Don't lose existing notes.

After saving, tell the user: "Your research is saved. Open the dashboard (Research tab) to view and edit it, or run `/product-marketing` to promote any key findings into your main context file."
