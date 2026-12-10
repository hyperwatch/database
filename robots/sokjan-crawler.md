---
name: Sokjan Crawler
operator: Nicodemus Project
website: https://sokjan.net
documentation: https://sokjan.net/about.html
category: research
robots_txt_token: Sokjan Crawler
respects_robots_txt: yes
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: Sokjan Crawler
  identity: null
last_checked: 2026-12-10
---

# Sokjan Crawler

## Description

Sokjan Crawler is run by the Nicodemus Project (sokjan.net). Its site describes it as a private
research web crawler used for search experimentation and language-model tooling, running from a
self-hosted lab environment, and not a mass-indexing or advertising crawler. The contact address on
its site is `admin@sokjan.net`.

## Behavior

According to its site, Sokjan obeys `robots.txt`, honours crawl directives, and is tuned for low
request rates. The user agent seen contains `Nutch-1.19`, which points to Apache Nutch; the site
does not say so. JavaScript rendering is not documented.

## User agents

Exact strings, one per line:

```
Sokjan Crawler/Nutch-1.19 (Private research crawler; https://sokjan.net; admin@sokjan.net)
Sokjan Crawler/1.0 (+https://sokjan.net/)
```

The second string is the one the operator's page documents; the first is the one seen on
2026-12-10.

## Observed HTTP headers

Based on dozens of requests seen on 2026-12-10. Hyperwatch does not verify this robot, so other
clients using its name may be included. `accept-encoding` is left out: the CDN normalizes it.

| Header | Values (share of requests) |
|---|---|
| `accept` | `text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8` (100%) |
| `accept-language` | `en-us,en-gb,en;q=0.7,*;q=0.3` (100%) |
| `accept-charset` | `utf-8,iso-8859-1;q=0.7,*;q=0.7` (100%) |

## Blocking with robots.txt

```
User-agent: Sokjan Crawler
Disallow: /
```

Its site gives this rule, and `Crawl-delay: 10` to allow it gently. The `robots.txt` of sokjan.net
itself names `Sokjan` (allowed everywhere), not `Sokjan Crawler`; the site does not say whether the
robot also obeys that token.

## IP ranges and verification

None published.

### Observed

Requests with this user agent seen on 2026-12-10. The operator publishes no ranges or hostnames,
so other clients using its name may be among them.

Networks:

- AS11427 Spectrum (Charter), an access network, a single address

## Hyperwatch

`@hyperwatch/useragent` 4.1.1 (the version Hyperwatch 5.7.0 depends on) parses both strings above
as family `Sokjan Crawler`. Hyperwatch has no rule for this robot: `src/modules/identity.js` has no `case` for the family, and the fallbacks (hostname only, Google's fetcher pools, signature) do not name it. It sets no identity, and the operator publishes no range, hostname or Web Bot Auth key directory to check against.

## Misc

The site's pages (home and About) are the only documentation found: no `/bot` page exists (404).

## Sources

- https://sokjan.net/ (checked 2026-12-10)
- https://sokjan.net/about.html (checked 2026-12-10)
- https://sokjan.net/robots.txt (checked 2026-12-10)
- https://sokjan.net/bot (checked 2026-12-10, returns 404)
