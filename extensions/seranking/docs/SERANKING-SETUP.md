# SE Ranking extension setup

SE Ranking's API exposes traditional SEO data (SERP, backlinks,
competitors) PLUS AI Share-of-Voice across 5 AI platforms — the
single largest "AI citation" coverage of any vendor in 2026.

## Get an API key

https://seranking.com/api — pricing is unit-based; the AI visibility endpoint costs ~5 units per query (1 per platform).

## Configure

Set `SERANKING_API_KEY` in one of:

- Your shell environment (`export SERANKING_API_KEY=...`), or
- Your Claude Code settings (`~/.claude/settings.json`) under an `env` block:

```json
{
  "env": {
    "SERANKING_API_KEY": "your-key-here"
  }
}
```

Restart Claude Code.

## Verify

```
/seo seranking ai-visibility "Claude SEO"
```

Expected output: percentages per platform (ChatGPT, Gemini, Perplexity, AI Overviews, AI Mode) with sample-size confidence notes.

## Rotate key

Update `SERANKING_API_KEY` and restart Claude Code.

## Uninstall

Remove `SERANKING_API_KEY` from your env or `settings.json`.
