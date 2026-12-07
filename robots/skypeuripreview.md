---
name: SkypeUriPreview
operator: Microsoft
website: https://www.microsoft.com
documentation: https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges
category: social-preview
robots_txt_token: null
respects_robots_txt: unknown
verification:
  method: ip-list
  ip_list: https://endpoints.office.com/endpoints/worldwide?clientrequestid=b10c5ed1-bad1-445f-b386-b919946339a7&ServiceAreas=Skype
  hostnames: []
hyperwatch:
  family: SkypeUriPreview
  identity: Microsoft Teams
last_checked: 2026-12-07
---

# SkypeUriPreview

## Description

SkypeUriPreview is the link preview robot of Microsoft Teams (formerly Skype): when a link is
shared in a chat, it fetches the page to build the preview.

## Behavior

Not documented. Microsoft has no page about this robot.

## User agents

Exact strings, one per line:

```
Mozilla/5.0 (Windows NT 6.1; WOW64) SkypeUriPreview Preview/0.5 skype-url-preview@microsoft.com
```

Microsoft documents no user agent string. This one was seen in requests.

## Observed HTTP headers

No requests from this robot were captured with their headers yet.

## Blocking with robots.txt

Microsoft documents no `robots.txt` token and does not say whether this robot reads `robots.txt`.

## IP ranges and verification

Microsoft publishes the addresses of Microsoft Teams in the Microsoft 365 endpoints web service,
https://endpoints.office.com/endpoints/worldwide?clientrequestid=<GUID>&ServiceAreas=Skype (JSON
array of endpoint sets, each with `ips` and `urls`), described at
https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges. On 2026-12-07 the
service's latest version was 2026113000. Endpoint sets 11 and 12 hold the addresses: 9 prefixes
together (`52.112.0.0/14`, `52.122.0.0/15` and 7 IPv6 prefixes). Microsoft does not say that
SkypeUriPreview uses them. Requests seen with this user agent on 2026-12-07 all came from these
prefixes. No reverse DNS hostname or ASN is documented.

## Hyperwatch

`@hyperwatch/useragent` returns the family `SkypeUriPreview`. The identity rule comes with
https://github.com/hyperwatch/hyperwatch/pull/808 (not released yet): `src/modules/identity.js` sets
the identity `Microsoft Teams` when the address is in the published list
(`microsoft-teams-ips.json`: endpoint sets 11 and 12 of the Microsoft 365 endpoints web service,
9 prefixes). Microsoft does not document that the robot uses them.

## Misc

Nothing else documented.

## Sources

- https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges (checked 2026-12-07)
- https://endpoints.office.com/endpoints/worldwide?clientrequestid=b10c5ed1-bad1-445f-b386-b919946339a7&ServiceAreas=Skype (checked 2026-12-07)
