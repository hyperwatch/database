---
name: Bravebot
operator: Brave Software
website: https://brave.com
documentation: https://search.brave.com/help/brave-search-crawler
category: search-engine
robots_txt_token: null
respects_robots_txt: unknown
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: Bravebot
  identity: Brave
last_checked: 2026-12-07
---

# Bravebot

## Description

Bravebot is the crawler of Brave Search, the search engine of Brave Software. It discovers new pages
and indexes their content.

## Behavior

Brave says its crawler is partly powered by information from users who enabled the Web Discovery
Project in Brave browser's search settings (off by default). It says a page that Googlebot cannot
crawl will not be crawled by Brave Search's bot either. Crawl rate, JavaScript rendering and
`Crawl-delay` are not documented.

## User agents

Exact strings, one per line:

```
Bravebot/1.0 (+https://search.brave.com/help/brave-search-crawler)
```

This string was seen in requests. Brave's page says the crawler "does not advertise a differentiated
user agent", and gives no user agent string.

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Brave names no `robots.txt` token. It says a page not crawlable by Googlebot will not be crawled by
Brave Search's bot, so rules for `Googlebot` apply, according to that page. It also says `robots.txt`
does not prevent a page from being indexed: to delist a page, use the `noindex` robots directive
and ask Brave to fetch the page again through the form linked on its page.

## IP ranges and verification

None published. Brave documents no IP list, reverse DNS hostname or ASN.

### Observed

Requests with this user agent seen on 2026-12-07 came from addresses of a single `/24` network. Their
reverse DNS names, confirmed by a forward lookup, end with `.searchbot.brave.app`. The operator
publishes no ranges or hostnames.

Hostnames: `*.searchbot.brave.app`

Networks:

- `209.135.183.0/24`

## Hyperwatch

`@hyperwatch/useragent` returns the family `Bravebot`. The identity rule comes with
https://github.com/hyperwatch/hyperwatch/pull/808 (not released yet): `src/modules/identity.js`
sets the identity `Brave` on the forward-confirmed hostname `.searchbot.brave.app`, at any depth.
The hostname is not documented by Brave.

## Misc

Brave's page also covers delisting pages (including pages with personal data) and the Web Discovery
Project.

## Sources

- https://search.brave.com/help/brave-search-crawler (checked 2026-12-07)
