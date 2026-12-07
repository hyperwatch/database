---
name: TransferWise-Webhook
operator: Wise
website: https://wise.com
documentation: https://docs.wise.com/api-docs/features/webhooks-notifications
category: webhook
robots_txt_token: null
respects_robots_txt: unknown
verification:
  method: ip-list
  ip_list: https://docs.wise.com/api-docs/features/webhooks-notifications
  hostnames: []
hyperwatch:
  family: TransferWise-Webhook
  identity: Wise
last_checked: 2026-12-07
---

# TransferWise-Webhook

## Description

The webhook sender of the Wise API (Wise was TransferWise). It posts the notifications of the events
of a Wise application or profile (a transfer changing state, a balance credited or debited) to the URL a Wise
API user subscribed.

## Behavior

Wise says all webhook callbacks are HTTP `POST` requests. It retries failures with an exponential
backoff (1 minute first, doubling, up to 24 hours), then daily; automatic retries of one event share
an `X-Delivery-Id` header. It honors `Retry-After`. `robots.txt` handling is not documented.

## User agents

Not documented on the page checked. `@hyperwatch/useragent` 4.1.1 returns the family
`TransferWise-Webhook` for the user agent `TransferWise-Webhook`.

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Not documented. A webhook sender posts to a URL its user subscribed and has no `robots.txt` token;
stop the notifications by removing the subscription.

## IP ranges and verification

Wise lists the addresses to allow for webhook delivery in its documentation (a page, not a list file;
checked 2026-12-07): two production `/24` blocks, six individual production addresses to use if a `/24` can't be allowed,
three more individual production addresses to add in both cases, and six sandbox addresses. Wise says individual addresses can change and the full blocks are more reliable,
and that allowlisting should not be the only control (HTTPS, mTLS or payload verification
too). No reverse DNS names are documented.

## Hyperwatch

`@hyperwatch/useragent` returns the family `TransferWise-Webhook`. In Hyperwatch `main` at bb94414,
`src/modules/identity.js` sets the identity `Wise` for that family on a cloud hostname
(`hostname` ending with `.eu-central-1.compute.amazonaws.com`, not forward-confirmed), so any customer of
AWS in that region passes. Falls short of Wise's documentation: the published addresses are not used.

## Sources

- https://docs.wise.com/api-docs/features/webhooks-notifications (checked 2026-12-07)
