---
name: Andi-SearchBot
operator: Andi
website: https://andiai.com
documentation: https://andiai.com/bot
category: search-engine
robots_txt_token: Andi-SearchBot
respects_robots_txt: yes
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: Andi-SearchBot
  identity: null
last_checked: 2026-12-10
---

# Andi-SearchBot

## Description

Andi-SearchBot is the crawler of Andi (andiai.com), a search engine. It indexes pages for Andi's
search. Andi documents it on one page together with AndiFeedBot and Andi-User.

## Behavior

According to Andi, Andi-SearchBot indexes pages for search and obeys `robots.txt` rules that name it
and `noindex` tags: a page excluded by either stays out of Andi's search index. Andi says it never
trains AI models on publisher content, and that it records each publisher's stated preferences on
how content may be used and passes them through its API. Crawl rate, JavaScript rendering and
`Crawl-delay` are not documented.

## User agents

Exact strings, one per line:

```
Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Andi-SearchBot/1.0; +https://andiai.com/bot) Chrome/W.X.Y.Z Safari/537.36
Andi-SearchBot/1.0 (+https://andiai.com/bot)
```

`W.X.Y.Z` is a current Chrome version. Andi says the short form appears on API and feed requests
(for example, a Wikipedia summary fetched for a person).

## Observed HTTP headers

Based on 47 requests with the short Andi-SearchBot user agent, seen on 2026-12-10. Hyperwatch
does not verify this robot, so other clients using its name may be included. `accept-encoding` is
left out: the CDN normalizes it.

| Header | Values (share of requests) |
|---|---|
| `accept` | `*/*` (46 of 47), `text/markdown` (1) |
| `accept-language` | `*` (47 of 47) |
| `sec-fetch-mode` | `cors` (47 of 47) |

Andi documents that this robot sends a `From: hello+publishers@andiai.com` header on page fetches.
It was not seen on these requests.

## Blocking with robots.txt

```
User-agent: Andi-SearchBot
Disallow: /
```

AndiFeedBot has its own token, and a rule for it applies to feed reading only; otherwise
Andi-SearchBot's rules apply to it. Andi-User is not covered by a documented rule. `AndiBot` is the
name of Andi's original assistant: a rule for it applies to Andi's AI answers, not to search.

## IP ranges and verification

None published. Andi documents no IP list, reverse DNS hostnames or Web Bot Auth signatures.

### Observed

Requests with an Andi user agent seen on 2026-12-10. The operator publishes no ranges or hostnames,
so other clients using its name may be among them.

Networks:

- AS8075 Microsoft (Azure), hosting, a single address

The address had no reverse DNS name. The requests carried no Web Bot Auth signature.

## Hyperwatch

`@hyperwatch/useragent` 4.1.1 (the version Hyperwatch 5.7.0 depends on) parses both strings above
as family `Andi-SearchBot`. Hyperwatch has no rule for this robot: `src/modules/identity.js` has no `case` for the family, and the fallbacks (hostname only, Google's fetcher pools, signature) do not name it. It sets no identity, and the operator publishes no range, hostname or Web Bot Auth key directory to check against.

## Misc

Andi's other robots are [AndiFeedBot](andifeedbot.md) and [Andi-User](andi-user.md). Andi gives
`hello+publishers@andiai.com` as the contact for questions or problems.

## Sources

- https://andiai.com/bot (checked 2026-12-10)
