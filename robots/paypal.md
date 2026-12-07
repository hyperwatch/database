---
name: PayPal
operator: PayPal
website: https://www.paypal.com
documentation: https://developer.paypal.com/api/nvp-soap/ipn/
category: webhook
robots_txt_token: null
respects_robots_txt: unknown
verification:
  method: none
  ip_list: null
  hostnames: []
hyperwatch:
  family: PayPal
  identity: PayPal
last_checked: 2026-12-07
---

# PayPal

## Description

PayPal's Instant Payment Notification (IPN) sender. PayPal says merchants create an IPN listener
page and give its URL in their PayPal account profile, and PayPal "then sends notifications of all
transaction-related events to that URL" as a secure form POST.

## Behavior

PayPal says IPN is not real-time: messages can be lost or delayed, and the service resends them
until the listener acknowledges them, for up to 4 days. PayPal calls the NVP/SOAP APIs, which
include IPN, legacy APIs it continues to support. Request rate and `robots.txt` handling are not
documented.

## User agents

Not documented on the page checked. `@hyperwatch/useragent` 4.1.1 returns the family `PayPal` for
`PayPal/AUHD-1.0-1` and `PayPal IPN` for `PayPal IPN ( https://www.paypal.com/ipn )`.

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Not documented. A notification sender posts to an endpoint the merchant configured and has no
`robots.txt` token; stop the notifications by removing the listener URL in the PayPal profile.

## IP ranges and verification

None published on the page checked.

## Hyperwatch

`@hyperwatch/useragent` returns the family `PayPal` or `PayPal IPN`. In Hyperwatch `main` at
bb94414, `src/modules/identity.js` sets the identity `PayPal` for both families on a
forward-confirmed hostname ending with `.paypal.com`. There is no list and no "hostname only"
fallback. PayPal documents neither addresses nor hostnames.

## Sources

- https://developer.paypal.com/api/nvp-soap/ipn/ (checked 2026-12-07)
