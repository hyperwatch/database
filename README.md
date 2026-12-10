# Hyperwatch robot database

One Markdown file per robot (crawler, fetcher, link preview, monitoring agent) in
[`robots/`](robots/), describing who runs it, what it does, how it identifies itself, how to block it
with `robots.txt`, and how to verify that a request really comes from it.

Each file starts with YAML front matter for tools, followed by sections for people. See
[`TEMPLATE.md`](TEMPLATE.md).

[`identities.md`](identities.md) lists every identity Hyperwatch sets, how it checks it, and the robot
files it covers. [`AGENTS.md`](AGENTS.md) is the procedure
for adding or updating robots.

## Robots

| Robot | Operator | Category | Verification | Hyperwatch identity |
|---|---|---|---|---|
| [360Spider](robots/360spider.md) | 360 Search (Qihoo 360) | search-engine | ip-list | 360Spider |
| [academyforinternetresearch.org](robots/academyforinternetresearch.org.md) | Unknown | unknown | none | - |
| [AdsBot-Google](robots/adsbot-google.md) | Google | marketing | both | Google Special Crawlers |
| [AhrefsBot](robots/ahrefsbot.md) | Ahrefs | seo | both | Ahrefs |
| [AhrefsSiteAudit](robots/ahrefssiteaudit.md) | Ahrefs | seo | both | Ahrefs |
| [aidealioBot](robots/aidealiobot.md) | Aidealio | search-engine | web-bot-auth | Aidealio |
| [AIWebIndex](robots/aiwebindex.md) | Aleksma Ai, Inc. (Lyrenth) | ai-search | both | Lyrenth |
| [alexa site audit](robots/alexa-site-audit.md) | Alexa Internet (Amazon); service shut down | seo | none | Alexa |
| [AliyunSecBot](robots/aliyunsecbot.md) | Alibaba Cloud (by its user agent's contact address; not confirmed by Alibaba documentation) | other | none | AliyunSecBot |
| [amazon-Quick-on-behalf-of](robots/amazon-quick-on-behalf-of.md) | Amazon Web Services | other | ip-list | Amazon Quick |
| [Amazonbot](robots/amazonbot.md) | Amazon | ai-training | ip-list | Amazonbot |
| [AmberAI-SourceReader](robots/amberai-sourcereader.md) | Unknown | unknown | none | - |
| [Amzn-SearchBot](robots/amzn-searchbot.md) | Amazon | ai-search | ip-list | Amazon SearchBot |
| [Amzn-User](robots/amzn-user.md) | Amazon | ai-assistant | ip-list | Amazon User |
| [Andi-SearchBot](robots/andi-searchbot.md) | Andi | search-engine | none | - |
| [Andi-User](robots/andi-user.md) | Andi | user-triggered | none | - |
| [AndiFeedBot](robots/andifeedbot.md) | Andi | search-engine | none | - |
| [AntiCloneBot](robots/anticlonebot.md) | AntiClone | security | web-bot-auth | AntiClone |
| [Applebot](robots/applebot.md) | Apple | search-engine | both | Applebot |
| [Aranet-SearchBot](robots/aranet-searchbot.md) | Unknown | unknown | none | Aranet |
| [archive.org_bot](robots/archive.org_bot.md) | Internet Archive | archive | none | Archive.org |
| [Arquivo-web-crawler](robots/arquivo-web-crawler.md) | Arquivo.pt (Portuguese Web Archive) | archive | ip-list | Arquivo |
| [AwarioBot](robots/awariobot.md) | Awario | marketing | none | WebMeUp |
| [AzureAI-SearchBot](robots/azureai-searchbot.md) | Microsoft (by its name; not confirmed by Microsoft documentation) | unknown | none | - |
| [Baiduspider](robots/baiduspider.md) | Baidu | search-engine | reverse-dns | Baidu |
| [Barkrowler](robots/barkrowler.md) | Babbar.tech | seo | both | Babbar |
| [BelleaireCrawler](robots/belleairecrawler.md) | Unknown | unknown | none | - |
| [BinaryEdge](robots/binaryedge.md) | Coalition, Inc. | security | both | BinaryEdge |
| [bingbot](robots/bingbot.md) | Microsoft | search-engine | both | Bing |
| [BitMoversBot](robots/bitmoversbot.md) | Byte Dev Limited | research | none | - |
| [bl.uk_lddc_bot](robots/bl.uk_lddc_bot.md) | British Library (UK legal deposit libraries) | archive | none | British Library |
| [BLEXBot](robots/blexbot.md) | WebMeUp | seo | reverse-dns | WebMeUp |
| [BluechipBacklinks](robots/bluechipbacklinks.md) | Bluechip Backlinks | seo | none | Bluechip Backlinks |
| [bne.es_bot](robots/bne.es_bot.md) | Biblioteca Nacional de España (BNE), Archivo de la Web Española | archive | none | - |
| [bnf.fr_bot](robots/bnf.fr_bot.md) | Bibliothèque nationale de France (BnF) | archive | none | BnF.fr |
| [Bravebot](robots/bravebot.md) | Brave Software | search-engine | none | Brave |
| [Buck](robots/buck.md) | Hypefactors | marketing | none | - |
| [Bytespider](robots/bytespider.md) | ByteDance | unknown | none | Bytespider |
| [CCBot](robots/ccbot.md) | Common Crawl Foundation | archive | both | Common Crawl |
| [CensysInspect](robots/censysinspect.md) | Censys, Inc. | security | ip-list | Censys |
| [ChatGPT Agent](robots/chatgpt-agent.md) | OpenAI | ai-assistant | web-bot-auth | ChatGPT Agent |
| [ChatGPT-User](robots/chatgpt-user.md) | OpenAI | ai-assistant | ip-list | ChatGPT |
| [ClatterLabsSearchBot](robots/clatterlabssearchbot.md) | Unknown | unknown | none | - |
| [Claude-SearchBot](robots/claude-searchbot.md) | Anthropic | ai-search | ip-list | Claude |
| [Claude-User](robots/claude-user.md) | Anthropic | ai-assistant | ip-list | Claude |
| [ClaudeBot](robots/claudebot.md) | Anthropic | ai-training | ip-list | Claude |
| [Cliqzbot](robots/cliqzbot.md) | Cliqz GmbH (shut down in 2020) | search-engine | none | Cliqz |
| [ClueWeb-Crawler](robots/clueweb-crawler.md) | Carnegie Mellon University (Language Technologies Institute) | research | none | CMU |
| [coccocbot](robots/coccocbot.md) | Cốc Cốc Company Limited | search-engine | reverse-dns | Coc Coc |
| [CriminalIP](robots/criminalip.md) | AI SPERA (Criminal IP) | security | none | - |
| [DataForSeoBot](robots/dataforseobot.md) | DataForSEO | seo | both | DataForSeo |
| [Dataprovider.com](robots/dataprovider.com.md) | Dataprovider.com | marketing | reverse-dns | Dataprovider.com |
| [Daum](robots/daum.md) | Kakao (Daum) | search-engine | ip-list | Daum |
| [Discordbot](robots/discordbot.md) | Discord | social-preview | ip-list | Discord |
| [dksearch-bot](robots/dksearch-bot.md) | Unknown | research | none | - |
| [DolfeEngineCrawler](robots/dolfeenginecrawler.md) | Unknown | unknown | none | Dolfe |
| [DotBot](robots/dotbot.md) | Moz | seo | none | Moz |
| [DuckAssistBot](robots/duckassistbot.md) | DuckDuckGo | ai-search | ip-list | DuckDuckGo |
| [DuckDuckBot](robots/duckduckbot.md) | DuckDuckGo | search-engine | ip-list | DuckDuckGo |
| [ElevenlabsBot](robots/elevenlabsbot.md) | ElevenLabs | ai-assistant | none | - |
| [ElevenlabsCrawler](robots/elevenlabscrawler.md) | ElevenLabs | ai-training | none | - |
| [ev-crawler](robots/ev-crawler.md) | Headline | other | none | Headline |
| [ExaSearchBot](robots/exasearchbot.md) | Exa | ai-search | web-bot-auth | Exa |
| [ExaSearchBot-Images](robots/exasearchbot-images.md) | Exa | ai-search | web-bot-auth | Exa |
| [ExaUser](robots/exauser.md) | Exa | ai-assistant | web-bot-auth | Exa |
| [facebookexternalhit](robots/facebookexternalhit.md) | Meta | social-preview | ip-list | Facebook |
| [FlipboardProxy](robots/flipboardproxy.md) | Flipboard | social-preview | none | Flipboard |
| [ForestEngine](robots/forestengine.md) | F.O.R.E.S.T. L.L.C (Forest) | security | ip-list | Forest |
| [FreeSerpAIBot](robots/freeserpaibot.md) | FreeSerp | search-engine | none | - |
| [fyndbot](robots/fyndbot.md) | Fynd | search-engine | none | - |
| [GenomeCrawlerd](robots/genomecrawlerd.md) | Nokia (Deepfield) | security | ip-list | Deepfield |
| [github-camo](robots/github-camo.md) | GitHub | user-triggered | none | GitHub Camo |
| [Google Favicon](robots/google-favicon.md) | Google | other | none | Google Proxy |
| [Google-Agent](robots/google-agent.md) | Google | ai-assistant | ip-list | Google Agent |
| [Googlebot](robots/googlebot.md) | Google | search-engine | both | Googlebot |
| [GoogleDocs](robots/googledocs.md) | Google | other | none | Google Proxy |
| [GoogleImageProxy](robots/googleimageproxy.md) | Google | user-triggered | none | Google Proxy |
| [GooglePlusBot](robots/googleplusbot.md) | Google | social-preview | none | Google Proxy |
| [GPTBot](robots/gptbot.md) | OpenAI | ai-training | ip-list | OpenAI GPTBot |
| [HackerTarget](robots/hackertarget.md) | Hacker Target Pty Ltd | security | reverse-dns | HackerTarget |
| [HaloBot](robots/halobot.md) | HaloScan | seo | ip-list | HaloScan |
| [HappyApps-WebCheck](robots/happyapps-webcheck.md) | Happy Apps, LLC | monitoring | none | Happy Apps |
| [heritrix (Image-Meta)](robots/image-meta.md) | Erie Data Systems, LLC | search-engine | none | - |
| [HubSpot Crawler](robots/hubspot-crawler.md) | HubSpot | seo | ip-list | HubSpot |
| [Hyperlink](robots/hyperlink.md) | Unknown | unknown | none | Meta |
| [HyperSearchBot](robots/hypersearchbot.md) | EcoGPT | ai-search | ip-list | EcoGPT |
| [ibou-search](robots/ibou-search.md) | ibou | search-engine | both | ibou |
| [IbouBot](robots/iboubot.md) | ibou | search-engine | both | ibou |
| [ICC-Crawler](robots/icc-crawler.md) | National Institute of Information and Communications Technology (NICT), Universal Communication Research Institute | research | ip-list | NICT |
| [IdarusBot](robots/idarusbot.md) | Idarus | search-engine | ip-list | Idarus |
| [Iframely](robots/iframely.md) | Itteco Software Corp. (Iframely) | social-preview | both | Iframely |
| [image-crawler](robots/image-crawler.md) | Unknown | unknown | none | - |
| [InfoTigerBot](robots/infotigerbot.md) | Infotiger UG (haftungsbeschränkt) | search-engine | reverse-dns | InfoTiger |
| [Infrawatch](robots/infrawatch.md) | Infrawatch Limited | security | none | Infrawatch |
| [internet-census.org](robots/internet-census.org.md) | Internet Census Group (led by BitSight Technologies, Inc.) | security | reverse-dns | Internet Census |
| [IsonSearchBot](robots/isonsearchbot.md) | IsonAI (PT Epithre Teknologi Indonesia) | ai-search | ip-list | Ison |
| [JerryOSINT](robots/jerryosint.md) | unknown | research | none | - |
| [KakaoBot](robots/kakaobot.md) | Kakao | search-engine | ip-list | Kakao |
| [KamataBot](robots/kamatabot.md) | Kamata | marketing | web-bot-auth | Kamata |
| [Kaspersky CEREBRO](robots/kaspersky-cerebro.md) | Kaspersky | security | none | Kaspersky |
| [Keenable-User](robots/keenable-user.md) | Keenable.ai, Inc. | ai-assistant | ip-list | Keenable |
| [KeenableBot](robots/keenablebot.md) | Keenable.ai, Inc. | ai-search | ip-list | Keenable |
| [Linespider](robots/linespider.md) | LINE | search-engine | none | Line |
| [LinkCheckerBot](robots/linkcheckerbot.md) | LinkChecker.pro | seo | ip-list | LinkChecker |
| [LinkedInBot](robots/linkedinbot.md) | LinkedIn | social-preview | none | LinkedIn |
| [LinkupBot](robots/linkupbot.md) | Linkup | ai-search | ip-list | Linkup |
| [Mail.RU_Bot](robots/mail.ru_bot.md) | Mail.ru (by the link in its user agent; documentation not available) | unknown | none | Mail.RU |
| [MBCrawler](robots/mbcrawler.md) | Monitor Backlinks | seo | none | Monitor Backlinks |
| [MegaIndex.ru](robots/megaindex.ru.md) | MegaIndex | seo | none | MegaIndex.ru |
| [meta-externalagent](robots/meta-externalagent.md) | Meta | ai-training | ip-list | Meta |
| [meta-webindexer](robots/meta-webindexer.md) | Meta | ai-search | ip-list | Meta |
| [MJ12bot](robots/mj12bot.md) | Majestic-12 Ltd | seo | none | Majestic |
| [MojeekBot](robots/mojeekbot.md) | Mojeek | search-engine | both | Mojeek |
| [mwmbl](robots/mwmbl.md) | Mwmbl (open-source project; crawling done by volunteers) | search-engine | none | - |
| [NagetBot](robots/nagetbot.md) | Naget | ai-search | none | - |
| [Neevabot](robots/neevabot.md) | Neeva (shut down in 2023) | search-engine | none | Neevabot |
| [NumberLensBot](robots/numberlensbot.md) | unknown | unknown | none | - |
| [OAI-SearchBot](robots/oai-searchbot.md) | OpenAI | ai-search | ip-list | OpenAI SearchBot |
| [OctenSearchBot](robots/octensearchbot.md) | Octen | ai-search | web-bot-auth | Octen |
| [Pandalytics](robots/pandalytics.md) | Domainsbot Inc. | marketing | web-bot-auth | DomainsBot |
| [PayPal](robots/paypal.md) | PayPal | webhook | none | PayPal |
| [Perplexity-User](robots/perplexity-user.md) | Perplexity AI | ai-assistant | ip-list | Perplexity |
| [PerplexityBot](robots/perplexitybot.md) | Perplexity AI | ai-search | ip-list | Perplexity |
| [PetalBot](robots/petalbot.md) | Huawei (Petal Search) | search-engine | reverse-dns | PetalBot |
| [PingdomBot](robots/pingdombot.md) | SolarWinds (Pingdom) | monitoring | ip-list | Pingdom |
| [Pinterestbot](robots/pinterestbot.md) | Pinterest | social-preview | reverse-dns | Pinterest |
| [PoliasBot](robots/poliasbot.md) | Polias | search-engine | ip-list | Polias |
| [PostHogImageFetcherBot](robots/posthogimagefetcherbot.md) | PostHog | ai-training | web-bot-auth | PostHog |
| [proximic](robots/proximic.md) | Comscore, Inc. | marketing | web-bot-auth | Comscore |
| [Qwantbot](robots/qwantbot.md) | Qwant | search-engine | both | Qwant |
| [RavenCrawler](robots/ravencrawler.md) | Raven Tools (TapClicks, Inc.) | seo | none | - |
| [Reflectionbot](robots/reflectionbot.md) | Reflection AI | ai-training | both | Reflection |
| [Riddler](robots/riddler.md) | F-Secure (riddler.io is registered to WithSecure Corporation) | research | none | Riddler |
| [RiverBot](robots/riverbot.md) | River AI Inc. | ai-training | both | River |
| [RootCrawl](robots/rootcrawl.md) | RootCrawl (operated by DataChaser) | archive | both | RootCrawl |
| [RyteBot](robots/rytebot.md) | Semrush (formerly Ryte GmbH, acquired by Semrush in 2024) | seo | none | Semrush |
| [search.marginalia.nu](robots/search.marginalia.nu.md) | Marginalia Search | search-engine | ip-list | Marginalia |
| [SeekportBot](robots/seekportbot.md) | SISTRIX | search-engine | ip-list | Seekport |
| [SemanticScholarBot](robots/semanticscholarbot.md) | Allen Institute for AI (Ai2) | research | none | - |
| [SemrushBot](robots/semrushbot.md) | Semrush | seo | reverse-dns | Semrush |
| [SemrushBot-ESI](robots/semrushbot-esi.md) | Semrush | seo | none | Semrush |
| [SemrushBot-FT](robots/semrushbot-ft.md) | Semrush | seo | none | Semrush |
| [SemrushBot-OCOB](robots/semrushbot-ocob.md) | Semrush | seo | none | Semrush |
| [SemrushBot-SWA](robots/semrushbot-swa.md) | Semrush | seo | none | Semrush |
| [SenderBot](robots/senderbot.md) | Sender Online Marketing GmbH | marketing | none | - |
| [SentryUptimeBot](robots/sentryuptimebot.md) | Sentry | monitoring | ip-list | Sentry |
| [SEOkicks](robots/seokicks.md) | Jobkicks SLU (SEOkicks) | seo | none | SEOkicks |
| [SERankingBacklinksBot](robots/serankingbacklinksbot.md) | SE Ranking | seo | both | SE Ranking |
| [SeznamBot](robots/seznambot.md) | Seznam.cz, a.s. | search-engine | both | Seznam |
| [Shap-User](robots/shap-user.md) | Parallel Web Systems | ai-assistant | web-bot-auth | Parallel |
| [ShapBot](robots/shapbot.md) | Parallel Web Systems | ai-search | ip-list | Parallel |
| [Shields.io](robots/shields.io.md) | Shields.io (open-source project) | user-triggered | none | Shields.io |
| [Shodan](robots/shodan.md) | Shodan | security | none | Shodan |
| [Sirportly t.co expander](robots/sirportly.md) | Krystal Hosting Ltd (Sirportly) | other | none | Sirportly |
| [SiteAuditBot](robots/siteauditbot.md) | Semrush | seo | both | Semrush |
| [SkypeUriPreview](robots/skypeuripreview.md) | Microsoft | social-preview | none | Microsoft Teams |
| [Slack-ImgProxy](robots/slack-imgproxy.md) | Slack | user-triggered | none | Slack |
| [Slackbot-LinkExpanding](robots/slackbot-linkexpanding.md) | Slack | social-preview | none | Slack |
| [SleepBot](robots/sleepbot.md) | Unknown | unknown | none | SleepBot |
| [SofyaBot](robots/sofyabot.md) | Sofya | ai-search | both | Sofya |
| [Sogou web spider](robots/sogou-web-spider.md) | Sogou | search-engine | none | Sogou |
| [Sokjan Crawler](robots/sokjan-crawler.md) | Nicodemus Project | research | none | - |
| [SpiderFoot](robots/spiderfoot.md) | Intel 471 (SpiderFoot HX); the open-source version is run by its users | security | none | SpiderFoot |
| [SplitSignalBot](robots/splitsignalbot.md) | Semrush | seo | none | Semrush |
| [Stretchoid](robots/stretchoid.md) | Microsoft Corporation (by the domain's whois record; not stated on stretchoid.com) | security | none | Stretchoid |
| [Stripe](robots/stripe.md) | Stripe | webhook | ip-list | Stripe |
| [Stripebot](robots/stripebot.md) | Stripe | other | reverse-dns | Stripe |
| [SubstackContentFetch](robots/substackcontentfetch.md) | Substack | unknown | web-bot-auth | Substack |
| [TalarionSearchBot](robots/talarionsearchbot.md) | Talarion, Inc. | ai-search | none | - |
| [TelegramBot](robots/telegrambot.md) | Telegram | social-preview | none | Telegram |
| [threadsearch](robots/threadsearch.md) | threadsearch | search-engine | web-bot-auth | threadsearch |
| [TikTokSpider](robots/tiktokspider.md) | TikTok (ByteDance), by its user agent; not confirmed by TikTok documentation | unknown | none | TikTok |
| [TransferWise-Webhook](robots/transferwise-webhook.md) | Wise | webhook | ip-list | Wise |
| [trendictionbot](robots/trendictionbot.md) | Trendiction S.A. (Luxembourg) | marketing | none | - |
| [TruvonBot](robots/truvonbot.md) | Truvon | ai-search | web-bot-auth | Truvon |
| [TUM GINO](robots/tum-gino.md) | Technical University of Munich (Chair of Network Architectures and Services) | research | both | TUM |
| [Twitterbot](robots/twitterbot.md) | X Corp. (formerly Twitter) | social-preview | both | Twitter |
| [um-LN](robots/um-ln.md) | Ubermetrics Technologies | marketing | none | Ubermetrics |
| [UptimeRobot](robots/uptimerobot.md) | UptimeRobot | monitoring | ip-list | Uptime Robot |
| [VelenPublicWebCrawler](robots/velenpublicwebcrawler.md) | Velen (for Hunter) | other | none | Velen |
| [VivianCrawler](robots/viviancrawler.md) | unknown | search-engine | none | - |
| [yacybot](robots/yacybot.md) | YaCy users (open-source peer-to-peer search engine project) | search-engine | none | - |
| [Yahoo! Slurp](robots/slurp.md) | Yahoo | search-engine | none | Yahoo |
| [YahooMailProxy](robots/yahoomailproxy.md) | Yahoo | user-triggered | ip-list | Yahoo |
| [YandexBot](robots/yandexbot.md) | Yandex | search-engine | reverse-dns | Yandex |
| [YepBot](robots/yepbot.md) | Ahrefs (Yep) | search-engine | both | Ahrefs |
| [Yeti](robots/yeti.md) | Naver | search-engine | both | Naver |
| [YisouSpider](robots/yisouspider.md) | Shenma (by Hyperwatch's hostname rule; not confirmed by Shenma documentation) | unknown | none | Shenma |
| [YouBot](robots/youbot.md) | You.com | search-engine | both | You.com |

## Front matter

| Field | Meaning |
|---|---|
| `name` | The robot's name, as in its user agent |
| `operator` | The company or project running it |
| `website`, `documentation` | Home page and robot documentation page |
| `category` | `search-engine`, `ai-training`, `ai-search`, `ai-assistant`, `seo`, `social-preview`, `archive`, `research`, `monitoring`, `marketing`, `user-triggered`, `security`, `webhook`, `other` or `unknown` |
| `robots_txt_token` | The `User-agent:` value it obeys in `robots.txt` |
| `respects_robots_txt` | What the operator states: `yes`, `partial`, `no` or `unknown` |
| `verification.method` | `ip-list`, `reverse-dns`, `both`, `web-bot-auth` or `none` |
| `verification.ip_list` | URL of the published address list, if any |
| `verification.hostnames` | Reverse DNS suffixes, if any |
| `hyperwatch.family` | Agent family returned by `@hyperwatch/useragent` |
| `hyperwatch.identity` | Identity set by Hyperwatch when the robot is verified, or `null` |
| `last_checked` | Date the sources were last checked |

The categories added for applications that decide by category:

- `user-triggered`: fetches a page or an image because a person asked for it at that moment (an
  image proxy for people reading mail or a page, a badge being viewed). Not a crawl set up in advance.
- `security`: scans the web or the Internet for threats, vulnerabilities, exposure or brand abuse.
- `webhook`: sends the notifications of an integration (payment notifications).

## Rules

- Facts come from the operator's own pages when they exist, with the sources listed at the end of
  each file and the date they were checked. What isn't documented says so.
- "Observed" parts describe what robots send and where they come from: user agents, HTTP headers,
  networks and reverse DNS hostnames. They never name the sites where they were observed, and never
  give request counts.
- Only the robot's own traffic is described. When it can be verified (published ranges, documented
  reverse DNS), requests that fail verification are left out: they come from other clients using its
  name.
- Observed networks are only listed for robots whose operator publishes no ranges, as prefixes
  (`/24` for IPv4, `/48` for IPv6) of hosting networks with their ASN. Access networks (ISPs,
  universities) are named, without prefixes. A user agent seen from many networks is described as
  reused, without a list.
- Observed reverse DNS hostnames are only listed when they differ from the documented ones, as
  patterns (`*.bc.googleusercontent.com`), with whether the name resolves back to the address
  (forward-confirmed).
- Observed headers come from requests the robot made itself. For a robot Hyperwatch can verify, only
  verified requests are counted. They were seen behind a CDN, which normalizes `accept-encoding` and
  adds conditional headers when revalidating its cache: those headers are left out.
- Verifying a robot means a published IP list, reverse DNS confirmed by a forward lookup, or a
  checked Web Bot Auth signature. The "Hyperwatch" section of each file says how Hyperwatch checks
  it today, including where it falls short of that.
