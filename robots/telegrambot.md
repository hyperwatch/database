---
name: TelegramBot
operator: Telegram
website: https://telegram.org
documentation: null
category: social-preview
robots_txt_token: null
respects_robots_txt: unknown
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: TelegramBot
  identity: Telegram
last_checked: 2026-12-07
---

# TelegramBot

## Description

TelegramBot is the robot that fetches a page when a link is shared in Telegram, to build the link
preview.

## Behavior

Not documented. Telegram has no page about this robot.

## User agents

Exact strings, one per line:

```
TelegramBot (like TwitterBot)
```

Telegram documents no user agent string. This one was seen in requests.

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Telegram documents no `robots.txt` token and does not say whether this robot reads `robots.txt`.

## IP ranges and verification

None published for this robot. Telegram publishes a list of its network ranges at
https://core.telegram.org/resources/cidr.txt (plain text, one prefix per line, 14 prefixes on
2026-12-07: 9 IPv4 and 5 IPv6, no generation date; the server's `Last-Modified` header says
2021-10-01). No page of core.telegram.org or telegram.org checked says what the list is for or that
it covers this robot. It contains `149.154.160.0/20`, which includes the address of the request
described below.

### Observed

Requests with this user agent seen on 2026-12-07 came from AS62041 (Telegram Messenger Inc.). Their
reverse DNS names, confirmed by a forward lookup, end with `.ptr.telegram.org`. Telegram documents
no hostnames.

Hostnames: `ip-*.ptr.telegram.org`

Networks:

- AS62041: `149.154.161.0/24`

## Hyperwatch

`@hyperwatch/useragent` returns the family `TelegramBot`. The identity rule comes with
https://github.com/hyperwatch/hyperwatch/pull/808 (not released yet): `src/modules/identity.js` sets
the identity `Telegram` on the forward-confirmed hostname `*.ptr.telegram.org`. The hostname is not
documented by Telegram. Hyperwatch does not use Telegram's published list.

## Misc

The user agent claims to be "like TwitterBot", Twitter's link preview robot.

## Sources

- https://core.telegram.org/resources/cidr.txt (checked 2026-12-07)
- https://core.telegram.org/bots, https://core.telegram.org/bots/faq, https://core.telegram.org/bots/webhooks,
  https://core.telegram.org/mtproto and https://telegram.org/faq (checked 2026-12-07): no mention of
  this robot
