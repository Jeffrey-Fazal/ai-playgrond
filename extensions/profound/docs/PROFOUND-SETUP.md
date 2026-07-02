# Profound extension setup

Profound (https://tryprofound.com) tracks brand mentions across LLMs as
a time-series — the complement to SE Ranking's on-demand sampling.

## Configure

Set `PROFOUND_API_KEY` in one of:

- Your shell environment (`export PROFOUND_API_KEY=...`), or
- Your Claude Code settings (`~/.claude/settings.json`) under an `env` block:

```json
{
  "env": {
    "PROFOUND_API_KEY": "your-key-here"
  }
}
```

Restart Claude Code.

## Verify

```
/seo profound citations "Claude SEO"
```

## Uninstall

Remove `PROFOUND_API_KEY` from your env or `settings.json`.

## When to use Profound vs. SE Ranking

| Use Profound | Use SE Ranking |
|---|---|
| Trend analysis (week-over-week brand mention drift) | Single-shot SoV measurement |
| ChatGPT + Perplexity deep coverage | All 5 platforms in one call |
| Alerts on citation rate change | Competitor-keyword gap analysis |

The two are complementary, not redundant. Install both for full AI
visibility coverage; install one if budget-constrained.
