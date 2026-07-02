# Unlighthouse extension setup

[Unlighthouse](https://unlighthouse.dev) is an MIT-licensed multi-page
Lighthouse runner that produces a single aggregate report. No API
quota, no credentials, no network egress beyond crawling the target.

## Prerequisites

- Node 18+ on `$PATH`. No API key needed — the CLI is fetched via `npx` on first use.

The `seo-unlighthouse` skill ships as part of the plugin — no separate install step.

To pre-warm the npm cache (avoids a ~10s delay on first run):

```bash
npx --yes unlighthouse-cli@^0.13 --help
```

## Verify

```
/seo unlighthouse https://example.com --max-routes 5
```

## When to use Unlighthouse vs. PageSpeed Insights

| Use Unlighthouse | Use PSI |
|---|---|
| Site has 100s of pages and you want every one audited | Single-URL focused audit |
| Offline / restricted environment | Field data from real Chrome users (CrUX) |
| CI-driven regression check post-deploy | Quick CLI/web-form check |
| Free / no quota concern | PSI quota OK for small sites |

PSI uses CrUX field data when available (real users); Unlighthouse
runs Lighthouse lab tests locally. For trustworthy CWV measurement
on production traffic, prefer PSI / CrUX.

## Uninstall

Uninstall the plugin via `/plugin`. The npx-cached CLI can be removed with `npm cache clean --force`.
