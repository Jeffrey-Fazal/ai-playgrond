# Ahrefs extension setup

Wires the official [`@ahrefs/mcp`](https://www.npmjs.com/package/@ahrefs/mcp) server into your Claude Code session so the `seo-ahrefs` skill can call live Ahrefs data.

## Prerequisites

- Node 18+ on `$PATH` (npx runs the MCP server on demand).
- An Ahrefs API token — get one at https://ahrefs.com/api.

## Configure

The MCP server is declared in the plugin manifest at `.claude-plugin/.mcp.json`. To activate it, set `AHREFS_API_TOKEN` in one of:

- Your shell environment (`export AHREFS_API_TOKEN=...` on Linux/macOS, `setx AHREFS_API_TOKEN ...` on Windows), or
- Your Claude Code settings (`~/.claude/settings.json`) under an `env` block:

```json
{
  "env": {
    "AHREFS_API_TOKEN": "your-token-here"
  }
}
```

Restart Claude Code. The `@ahrefs/mcp` package will be fetched via `npx` on first use.

## Verify

Open a new Claude Code session and ask:

```
/seo ahrefs metrics https://example.com
```

If you see "Ahrefs MCP not connected", either `AHREFS_API_TOKEN` isn't set or the npm cache is empty. Pre-warm the cache manually:

```bash
npx --yes --package=@ahrefs/mcp ahrefs-mcp --help
```

## Rotate token

Update `AHREFS_API_TOKEN` in your environment or `settings.json` and restart Claude Code.

## Cost model

Ahrefs charges per "unit". A unit covers most read endpoints (domain metrics, backlink data) at 1 unit each; bulk endpoints cost more. The `scripts/dataforseo_costs.py` cost tracker in this plugin generalises across vendors — see `references/cost-guardrails.md` in the `seo` skill for how to wire Ahrefs accounting.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error: AHREFS_API_TOKEN is empty` | Env var not set | Set `AHREFS_API_TOKEN` in your environment or `~/.claude/settings.json` and restart Claude Code |
| `npx: package not found` | Offline run / fresh machine | Run with internet on to pre-warm the npm cache |
| 401 from any `/seo ahrefs *` command | Token revoked / expired | Generate a new token at https://ahrefs.com/api and update the env var |
