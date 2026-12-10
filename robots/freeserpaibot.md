---
name: FreeSerpAIBot
operator: FreeSerp
website: https://freeserp.ai
documentation: null
category: search-engine
robots_txt_token: FreeSerpAIBot
respects_robots_txt: unknown
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: FreeSerpAIBot
  identity: null
last_checked: 2026-12-10
---

# FreeSerpAIBot

## Description

FreeSerpAIBot points to `https://freeserp.ai` in its user agent. FreeSerp is a free web search API
and MCP connector for AI agents. Its documentation says its web index (FreeSerp Global) comes from
"our own crawl", and that its site index is built by probing newly registered domains daily and
crawling the live ones. The pages do not name the robot that does this, so the link between
FreeSerpAIBot and that crawl comes from the user agent only.

## Behavior

Not documented. No bot page was found: `/bot`, `/crawler` and `/freeserpaibot` return 404, and the
API documentation (`/docs.php`) does not mention the robot or `robots.txt`.

## User agents

Exact strings, one per line:

```
Mozilla/5.0 (compatible; FreeSerpAIBot/1.0; +https://freeserp.ai)
```

## Observed HTTP headers

Based on dozens of requests seen on 2026-12-10. Hyperwatch does not verify this robot, so other
clients using its name may be included. `accept-encoding` is left out: the CDN normalizes it.

| Header | Values (share of requests) |
|---|---|
| `accept` | `text/html,application/xhtml+xml;q=0.9,*/*;q=0.5` (100%) |

## Blocking with robots.txt

```
User-agent: FreeSerpAIBot
Disallow: /
```

The token is taken from the user agent. Whether the robot obeys `robots.txt` is not documented.

## IP ranges and verification

None published.

### Observed

Requests with this user agent seen on 2026-12-10. The operator publishes no ranges or hostnames,
so other clients using its name may be among them.

Networks:

- AS49981 Worldstream, hosting, a single address

## Hyperwatch

`@hyperwatch/useragent` 4.1.1 (the version Hyperwatch 5.7.0 depends on) parses the string above as
family `FreeSerpAIBot`. Hyperwatch has no rule for this robot: `src/modules/identity.js` has no `case` for the family, and the fallbacks (hostname only, Google's fetcher pools, signature) do not name it. It sets no identity, and the operator publishes no range, hostname or Web Bot Auth key directory to check against.

## Misc

The `robots.txt` of freeserp.ai allows every crawler except on the search page (`/?`) and
`/getadmin`. That is a rule for visitors of its own site, not for this robot's own behavior.

## Sources

- https://freeserp.ai/ (checked 2026-12-10)
- https://freeserp.ai/docs.php (checked 2026-12-10)
- https://freeserp.ai/robots.txt (checked 2026-12-10)
- https://freeserp.ai/bot (checked 2026-12-10, returns 404)
