---
name: Andi-User
operator: Andi
website: https://andiai.com
documentation: https://andiai.com/bot
category: user-triggered
robots_txt_token: Andi-User
respects_robots_txt: unknown
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: Andi-User
  identity: null
last_checked: 2026-12-10
---

# Andi-User

## Description

Andi-User is the robot of Andi (andiai.com), a search engine, that fetches a page when someone
searching on Andi asks for it.

## Behavior

According to Andi, it fetches a page when a person searching on Andi asks for it. Whether it obeys
`robots.txt`, its crawl rate and JavaScript rendering are not documented.

## User agents

Exact strings, one per line:

```
Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Andi-User/1.0; +https://andiai.com/bot) Chrome/W.X.Y.Z Safari/537.36
Andi-User/1.0 (+https://andiai.com/bot)
```

`W.X.Y.Z` is a current Chrome version. Andi says the short form appears on API requests (for
example, a Wikipedia summary fetched for a person). Andi also says Andi-User sends a
`From: hello+publishers@andiai.com` header on page fetches.

## Observed HTTP headers

Based on fewer than 10 requests seen on 2026-12-10, with the long Andi-User user agent. Hyperwatch
does not verify this robot, so they may not be Andi's. `accept-encoding` is left out: the CDN
normalizes it.

| Header | Value |
|---|---|
| `accept` | `text/markdown, text/html;q=0.9, */*;q=0.8` |
| `accept-language` | `en-US,en;q=0.9` |
| `dnt` | `1` |
| `from` | `hello+publishers@andiai.com` |
| `sec-fetch-mode` | `cors` |

## Blocking with robots.txt

```
User-agent: Andi-User
Disallow: /
```

The token is taken from Andi's page. Andi documents no `robots.txt` rule for Andi-User. Andi's page
says a rule for `AndiBot`, the name of its original assistant, applies to Andi's AI answers.

## IP ranges and verification

None published. Andi documents no IP list, reverse DNS hostnames or Web Bot Auth signatures.

### Observed

The address that sent the Andi requests of 2026-12-10 is described in
[Andi-SearchBot](andi-searchbot.md#observed). It had no reverse DNS name.

## Hyperwatch

`@hyperwatch/useragent` 4.1.1 (the version Hyperwatch 5.7.0 depends on) parses both strings above
as family `Andi-User`. Hyperwatch has no rule for this robot: `src/modules/identity.js` has no `case` for the family, and the fallbacks (hostname only, Google's fetcher pools, signature) do not name it. It sets no identity, and the operator publishes no range, hostname or Web Bot Auth key directory to check against.

## Misc

Nothing else documented. Andi's other robots are [Andi-SearchBot](andi-searchbot.md) and
[AndiFeedBot](andifeedbot.md).

## Sources

- https://andiai.com/bot (checked 2026-12-10)
