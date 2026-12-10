---
name: AndiFeedBot
operator: Andi
website: https://andiai.com
documentation: https://andiai.com/bot
category: search-engine
robots_txt_token: AndiFeedBot
respects_robots_txt: yes
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: AndiFeedBot
  identity: null
last_checked: 2026-12-10
---

# AndiFeedBot

## Description

AndiFeedBot is the robot of Andi (andiai.com), a search engine, that reads publishers' news feeds
and news sitemaps for Andi's news. Andi describes it as a special case of
[Andi-SearchBot](andi-searchbot.md), the way Googlebot-News is of Googlebot.

## Behavior

According to Andi, it reads news feeds and news sitemaps. Crawl rate and `Crawl-delay` are not
documented.

## User agents

Exact strings, one per line:

```
AndiFeedBot/1.0 (+https://andiai.com/bot)
```

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

```
User-agent: AndiFeedBot
Disallow: /
```

A rule for AndiFeedBot applies to feed reading only; otherwise Andi-SearchBot's rules apply.

## IP ranges and verification

None published. Andi documents no IP list, reverse DNS hostnames or Web Bot Auth signatures.

## Hyperwatch

`@hyperwatch/useragent` 4.1.1 (the version Hyperwatch 5.7.0 depends on) parses the string above as
family `AndiFeedBot`. Hyperwatch has no rule for this robot: `src/modules/identity.js` has no `case` for the family, and the fallbacks (hostname only, Google's fetcher pools, signature) do not name it. It sets no identity, and the operator publishes no range, hostname or Web Bot Auth key directory to check against.

## Misc

Nothing else documented. Andi's other robots are [Andi-SearchBot](andi-searchbot.md) and
[Andi-User](andi-user.md).

## Sources

- https://andiai.com/bot (checked 2026-12-10)
