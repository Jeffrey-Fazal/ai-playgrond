# Bing Webmaster Tools + IndexNow extension setup

## What this gives you

1. **Bing Webmaster Tools API**: inbound links, crawl stats, search
   keywords, and competitor link comparison via
   `scripts/bing_webmaster.py` (already shipped with claude-seo).
2. **IndexNow URL submission** for Bing, Yandex, Seznam, Naver via
   `scripts/indexnow_submit.py`. The single POST hits all four
   engines.
3. A unified `seo-bing` skill that routes the right command at the
   right script.

## Configure

Set the following env vars in your shell or in `~/.claude/settings.json` (under an `env` block):

- **`BING_WEBMASTER_API_KEY`** — required. Get one at https://www.bing.com/webmasters/api
- **`INDEXNOW_KEY`** — optional. Any random 32+ char string. Only needed if you want IndexNow URL submission.
- **`INDEXNOW_KEY_LOCATION`** — optional. The URL where you serve the key file (see below).

Set only the vars you need. If `INDEXNOW_KEY` is missing, IndexNow tools are inactive but Bing tools still work.

Restart Claude Code after setting env vars.

## IndexNow setup checklist

1. Generate a key: `openssl rand -hex 32`
2. Save the key to a file at the **root** of your site, named `<key>.txt`,
   served at `https://example.com/<key>.txt`. The file body is the key.
3. Run:
   ```
   /seo bing verify-indexnow
   ```
   The verifier fetches your keyLocation URL and confirms the body
   matches the key — the #1 onboarding mistake.

## Microsoft Copilot citation

Microsoft Copilot pulls citations from the Bing index. Pages that
aren't in Bing aren't citable. IndexNow gets a page into Bing
within minutes vs. Bing's organic crawl which can take days. For
new content launches this is a meaningful indexing speed win.

## Uninstall

Remove the env vars from your shell / `settings.json`, or uninstall the plugin via `/plugin`.
