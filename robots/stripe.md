---
name: Stripe
operator: Stripe
website: https://stripe.com
documentation: https://docs.stripe.com/ips
category: webhook
robots_txt_token: null
respects_robots_txt: unknown
verification:
  method: ip-list
  ip_list: https://stripe.com/files/ips/ips_webhooks.json
  hostnames: []
hyperwatch:
  family: Stripe
  identity: Stripe
last_checked: 2026-12-07
---

# Stripe

## Description

Stripe's webhook sender. It posts the notifications of Stripe's payment platform (events such as a
completed payment) to the endpoint a Stripe user has set up. It does not crawl: [Stripebot](stripebot.md)
is Stripe's crawler.

## Behavior

Stripe documents the addresses "webhook notifications can come from" and the `Stripe-Signature`
header its webhook endpoints verify. A delivery that fails is retried: in live mode, Stripe
"attempts to deliver events to your destination for up to three days with an exponential back
off"; in a sandbox, "three times over the course of a few hours". Stripe doesn't guarantee the
order of events. Request rate, JavaScript rendering and `robots.txt` handling are not documented on
the pages checked.

## User agents

Stripe's pages checked do not give the user agent. `@hyperwatch/useragent` 4.1.1 returns the family
`Stripe` for:

```
Stripe/1.0 (+https://stripe.com/docs/webhooks)
```

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Not documented. A webhook sender posts to an endpoint its user configured and has no
`robots.txt` token; stop the notifications by removing the endpoint in the Stripe account.

## IP ranges and verification

Stripe publishes the webhook addresses on https://docs.stripe.com/ips, and as
https://stripe.com/files/ips/ips_webhooks.json (checked 2026-12-07): a JSON object with a `WEBHOOKS`
array of 15 IPv4 addresses. The list carries no generation date. Stripe says to contact
`api.stripe.com` by DNS name, never by IP address. No reverse DNS names are documented for webhooks.

## Hyperwatch

`@hyperwatch/useragent` returns the family `Stripe`. In Hyperwatch `main` at bb94414,
`src/modules/identity.js` sets the identity `Stripe` for the families `Stripe` and `Stripebot` on a
forward-confirmed hostname matching `crawl.stripe.com`, `*.crawl.stripe.com` or `ip-*.stripe.com`. A
"hostname only" fallback sets `Stripe` on the same forward-confirmed names whatever the user agent.
Falls short of Stripe's documentation: the published webhook list is not used (there is no
`stripe-ips.json` in `src/data/`), and `ip-*.stripe.com` is not documented by Stripe.

## Misc

- The identity `Stripe` covers both this file and [Stripebot](stripebot.md), whose category is
  `other`.

## Sources

- https://docs.stripe.com/ips (checked 2026-12-07)
- https://stripe.com/files/ips/ips_webhooks.json (checked 2026-12-07)
- https://docs.stripe.com/webhooks (checked 2026-12-07)
