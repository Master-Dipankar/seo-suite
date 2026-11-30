# Example: page analysis of python.org

Real output from seo-suite's bundled tools, run on **https://www.python.org/** on **2026-11-30**. It's here to show what the suite produces, not to critique the site. Every number below comes from the raw tool output in [`raw/`](raw/); nothing is estimated.

**Commands behind it** (what `/seo page` and `/seo technical` run under the hood):

```
claude-seo run page_checks.py --url https://www.python.org/ --json
claude-seo run transport_check.py --json https://www.python.org/
claude-seo run sitemap_discovery.py --json https://www.python.org/
claude-seo run agentic_check.py --json https://www.python.org/
claude-seo run pagespeed_check.py --strategy mobile --json https://www.python.org/
```

## Summary

| Area | Result | Source |
|---|---|---|
| On-page | 47 checks run: 3 medium, 2 low findings | `page_checks.json` |
| Security and HTTPS | TLS 1.3, valid certificate, HSTS preload-ready; 2 low, 2 info findings | `transport_check.json` |
| Sitemaps | None declared in robots.txt, none at the 4 common paths | `sitemap_discovery.json` |
| AI-agent readiness | Content renders without JavaScript, robots.txt reachable, real 404s; no llms.txt or Markdown version | `agentic_check.json` |
| Core Web Vitals | **Not measured.** Google's shared keyless PageSpeed quota was exhausted, so the suite reported the gap instead of guessing | `pagespeed.json` |

## Findings, by priority

**Medium**
1. **No canonical link.** Search engines choose the preferred URL themselves. Fix: add `<link rel="canonical" href="https://www.python.org/">`.
2. **No XML sitemap found.** None declared in robots.txt, and none at `/sitemap.xml`, `/sitemap_index.xml`, `/sitemap-index.xml` or `/wp-sitemap.xml`. Fix: publish a sitemap and reference it in robots.txt.
3. **Short title** (21 characters: "Welcome to Python.org"). It's a heuristic, not a Google rule, but a more descriptive title (30–60 characters) usually earns more clicks.
4. **Logo image without width and height**, so the layout can shift while it loads. Fix: add `width` and `height` to `/static/img/python-logo.png`.

**Low**
- **5 H1 headings** on the page. Google says there's no ideal number, but the most prominent heading should name the page.
- **4 generic link texts** ("More", "Learn more"). Descriptive anchors help users and search engines.
- **Content-Security-Policy is report-only**, so nothing is enforced.
- **X-Content-Type-Options: nosniff is missing.**

**Info**
- No Referrer-Policy and no Permissions-Policy header (browser defaults apply).
- No `llms.txt` and no Markdown version of the page. Both are optional, and Google Search ignores `llms.txt`.

## What's already good

- HTTPS with TLS 1.3 and a valid certificate that covers `python.org` and `*.python.org`.
- One-hop permanent redirect from http to https; `python.org` and `www.python.org` end at the same URL.
- HSTS with `includeSubDomains` and `preload`, meeting the preload requirements.
- Meta description, viewport, `lang`, charset and a complete Open Graph set are present.
- Valid JSON-LD (1 block, 0 invalid); no mixed content; no images missing alt text.
- Primary content is server-rendered (no JavaScript needed), and unknown URLs return a real 404.

## Not covered in this example

A full `/seo audit` also runs content quality (E-E-A-T), schema, performance, images, internal links, AI-search (GEO) and search-experience agents in parallel, and with your own Google API key it adds real Core Web Vitals and Search Console data.
