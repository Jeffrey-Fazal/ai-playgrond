# Firecrawl Setup Guide

## 1. Get your API key

1. Go to [firecrawl.dev/app/sign-up](https://www.firecrawl.dev/app/sign-up)
2. Create a free account (500 credits/month included)
3. Navigate to **API Keys** in the dashboard
4. Copy your API key (starts with `fc-`)

## 2. Set the env var

The MCP server is already declared in the plugin manifest at `.claude-plugin/.mcp.json`. To activate it, set `FIRECRAWL_API_KEY` in one of:

- Your shell environment (`export FIRECRAWL_API_KEY=fc-...` on Linux/macOS, `setx FIRECRAWL_API_KEY fc-...` on Windows), or
- Your Claude Code settings (`~/.claude/settings.json`) under an `env` block:

```json
{
  "env": {
    "FIRECRAWL_API_KEY": "fc-your-api-key-here"
  }
}
```

Restart Claude Code.

## 3. Verify

Start a new Claude Code session and try:

```
/seo firecrawl map https://example.com
```

You should see a list of discovered URLs. If you get a "tool not available" error, verify `FIRECRAWL_API_KEY` is set and restart Claude Code to reload MCP servers.

## 4. Understanding credits

| Operation | Credits used |
|-----------|-------------|
| `crawl` | 1 per page crawled |
| `scrape` | 1 per page |
| `map` | 0.5 per URL discovered |
| `search` | 1 per result returned |

**Free tier**: 500 credits/month, resets on your billing date.

**Tip**: Use `map` first (cheap) to see how many pages a site has, then decide how many to `crawl` (more expensive).
