---
name: Slack-ImgProxy
operator: Slack
website: https://slack.com
documentation: https://api.slack.com/robots
category: user-triggered
robots_txt_token: null
respects_robots_txt: no
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: Slack-ImgProxy
  identity: Slack
last_checked: 2026-12-07
---

# Slack-ImgProxy

## Description

Slack-ImgProxy is Slack's image proxy. It fetches and caches images posted into Slack channels.

## Behavior

Slack says proxying images this way hides detailed referrer information (which can include team or
project names), makes sure the images are served over HTTPS, and improves performance. Crawl rate,
redirect handling, size limits and caching duration are not documented.

## User agents

Exact strings, one per line:

```
Slack-ImgProxy 0.19 (+https://api.slack.com/robots)
Slack-ImgProxy (+https://api.slack.com/robots)
```

The first is the string on Slack's page. The second, without a version, was seen in requests.

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Slack says: "We do not currently honor `robots.txt` files." It offers to block embeds for a site on
request, through its contact form.

## IP ranges and verification

None published. Slack documents no IP list, reverse DNS hostname or ASN.

### Observed

Requests with this user agent seen on 2026-12-07 came from addresses with Amazon EC2 reverse DNS
names in several AWS regions (`eu-west-1`, `eu-west-2` and `eu-central-1`). The operator publishes no
ranges or hostnames.

## Hyperwatch

`@hyperwatch/useragent` returns the family `Slack-ImgProxy`. The identity rule comes with
https://github.com/hyperwatch/hyperwatch/pull/808 (not released yet): `src/modules/identity.js` sets
the identity `Slack` when the reverse DNS hostname ends with `.compute.amazonaws.com` or
`.compute-1.amazonaws.com`. This is a cloud hostname: any customer of AWS EC2 passes it, in any
region. Slack does not document where its robots run.

## Misc

- Slack's other robots are [Slackbot-LinkExpanding](slackbot-linkexpanding.md) and
  `Slackbot 1.0 (+https://api.slack.com/robots)` (API calls to integrated services, outgoing
  webhooks), which Hyperwatch parses as `Slackbot` and gives no identity.

## Sources

- https://api.slack.com/robots (checked 2026-12-07)
