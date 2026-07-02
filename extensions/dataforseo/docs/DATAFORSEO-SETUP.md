# DataForSEO Account Setup

Step-by-step guide to getting DataForSEO API credentials for the Claude SEO extension.

## 1. Create Account

1. Go to [app.dataforseo.com/register](https://app.dataforseo.com/register)
2. Sign up with your email address
3. Verify your email

New accounts include a free trial balance for testing.

## 2. Find API Credentials

1. Log in to [app.dataforseo.com](https://app.dataforseo.com)
2. Go to **API Access** in the left sidebar
3. Your credentials are:
   - **Username**: Your registered email address
   - **Password**: Your API password (set during registration)

These are the values you'll set in your env vars below.

## 3. Understanding Credits

DataForSEO uses a credit-based system:

- Each API call costs a small number of credits
- Different endpoints have different costs
- Credits are purchased in advance
- Monitor usage at [app.dataforseo.com/dashboard](https://app.dataforseo.com/dashboard)

**Typical costs per call:**

| Endpoint Type | Approximate Cost |
|--------------|-----------------|
| SERP (single query) | $0.001-0.003 |
| Keyword volume (per keyword) | $0.0005-0.002 |
| Backlink summary | $0.002-0.005 |
| Backlink list | $0.005-0.01 |
| On-page crawl (per page) | $0.01-0.05 |
| AI optimization (per call) | $0.01 |

## 4. Configure env vars

The DataForSEO MCP server is already declared in the plugin manifest at `.claude-plugin/.mcp.json` — you just need to set the credentials. Set the following in your shell environment or in `~/.claude/settings.json` under an `env` block:

```json
{
  "env": {
    "DATAFORSEO_USERNAME": "your-email@example.com",
    "DATAFORSEO_PASSWORD": "your-api-password"
  }
}
```

`ENABLED_MODULES` and `FIELD_CONFIG_PATH` are set by the plugin manifest with sensible defaults — you don't need to override them. To customise the enabled modules or point at a different field config, override those env vars in `settings.json`.

Restart Claude Code.

## 5. Verify

Start a new Claude Code session and run:

```
/seo dataforseo serp test query
```

If you see search results, the extension is working correctly.
