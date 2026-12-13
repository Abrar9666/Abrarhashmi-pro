# AI Platform & Crawler Matrix — abrarhashmi.cv

**Site:** https://abrarhashmi.cv/ (Abrar Hashmi, Founder, Abrar Hashmi Studios, Lahore, Pakistan)
**Date researched:** 13 December 2026
**Method:** Official operator documentation only (OpenAI, Anthropic, Perplexity, Google Search Central, Bing/Microsoft, IndexNow.org, Apple, Brave, DuckDuckGo, Meta, xAI, Mistral, You.com, Amazon, Cohere, Diffbot, Hive/ImageSift, Yandex, Baidu, X). Where official docs could not be fetched directly (Meta crawler page returned 403 to the fetcher; bing.com blocked by fetch policy), facts are taken from search-result excerpts quoting those official pages and are flagged. Anything not in official docs is written as **"not officially documented"** — no portals, endpoints, or crawler names have been invented.
**Existing robots.txt (given):** allows Googlebot, Bingbot, GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, anthropic-ai, PerplexityBot, Google-Extended, CCBot, plus `User-agent: * Allow: /`. Note: because `*` already allows everything, every "add" below is about *explicit, future-proof* permission (protects against a later blanket AI-bot block, WAF rule, or a crawler that follows a *named* group instead of `*`), not about unlocking anything currently blocked. Also note `anthropic-ai` is a legacy token — Anthropic's current documentation lists only ClaudeBot, Claude-SearchBot, Claude-User (see §2).

---

## 1. AI platform matrix

| Platform | Discovery method | Own crawler + exact user-agent token | Third-party index used | Publisher submission portal | Sitemap support | robots.txt requirements | Publisher dashboard | Recrawl / index request | Citation / referral measurement |
|---|---|---|---|---|---|---|---|---|---|
| **ChatGPT Search** (OpenAI) | Own crawl for search features; user-triggered fetch for questions | `OAI-SearchBot` (search; example UA `…compatible; OAI-SearchBot/1.4; +https://openai.com/searchbot`), `ChatGPT-User` (user fetch; robots.txt "may not apply"), `GPTBot` (training) | Not officially documented by name in current crawler docs (OpenAI's publishers FAQ has referred generically to third-party search providers; no provider named) | None — no submission portal documented | Not officially documented | Allow `OAI-SearchBot` to appear in search answers (opted-out sites "will not be shown in ChatGPT search answers, though can still appear as navigational links"); each bot's setting is independent; robots.txt changes take ~24h to reflect | None documented | None documented (no recrawl/index-request mechanism) | Referral links have carried `utm_source=chatgpt.com` per OpenAI's Publishers & Developers FAQ — **flag:** that FAQ page was reported retired/redirecting as of Dec 2026, so treat the parameter as observed behaviour, not a current documented guarantee; no citation dashboard |
| **Google AI Overviews** | Google Search index (grounding/RAG + query fan-out over ranked results) | `Googlebot` (same crawler as Search; no separate AI crawler). `Google-Extended` is a robots.txt *token*, not a crawler, and does **not** control AI Overviews | None — Google's own index | Google Search Console — https://search.google.com/search-console | Yes (Search Console Sitemaps report, Search Console API, or `Sitemap:` line in robots.txt) | Page must be indexed and snippet-eligible; must be included in Search generative AI features in Search Console; `nosnippet`/`max-snippet` can prevent use as direct input; `noindex` removes from Search incl. AI features | Search Console (incl. generative AI performance reports, rolled out 2026) | URL Inspection → Request indexing (few URLs); sitemap for many | Search Console generative AI reports: impressions/clicks/CTR from AI Overviews & AI Mode (also via Search Analytics API `scope=generativeAi`) |
| **Google AI Mode** | Same as AI Overviews — Google Search index, grounding + query fan-out | `Googlebot`; `Google-Extended` token does not control AI Mode | None — Google's own index | Google Search Console — https://search.google.com/search-console | Yes (as above) | Identical to AI Overviews (Google treats them the same for site owners) | Search Console generative AI reports | URL Inspection → Request indexing; sitemap | Same Search Console generative AI reports |
| **Gemini** (app / non-Search) | Grounding from Google Search index; model training from crawled content | `Googlebot` crawls; `Google-Extended` robots.txt token limits training + grounding in Gemini app / Vertex AI (not a crawler, no UA on the wire) | None — Google's own index | None separate (Search Console covers Search only) | Indirectly, via Google Search indexing | Allow Googlebot; do **not** disallow `Google-Extended` if Gemini grounding/training use is wanted; disallowing it does not affect Search inclusion/ranking | No Gemini-specific publisher dashboard documented | None Gemini-specific (Search Console request indexing covers the underlying index) | No separate Gemini citation/referral report documented |
| **Microsoft Copilot** | Bing search index ("Bing and Copilot search experiences rely on the same core crawling, indexing, and ranking foundation"); Copilot issues generated queries to Bing | `Bingbot` (no separate Copilot crawler documented) | None — Bing's own index (Copilot is a consumer of it) | Bing Webmaster Tools — https://www.bing.com/webmasters | Yes (submit in Bing Webmaster Tools; XML/RSS/Atom/text; also `Sitemap:` in robots.txt) | Allow `Bingbot`; a Bingbot-specific group overrides `*` for Bingbot, so repeat general rules there; `noindex` pages do not appear in Copilot experiences | Bing Webmaster Tools, incl. **AI Performance** report (public preview Feb 2026) | IndexNow ping; Submit URLs tool in Bing Webmaster Tools; sitemap resubmission | AI Performance report: total citations, cited pages, queries, citation share across Copilot, Bing AI summaries, select partner integrations (citations, not clicks) |
| **Perplexity** | Own crawl/index for search results; user-triggered fetch | `PerplexityBot` (search index; `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)`; explicitly *not* for foundation-model training), `Perplexity-User` (user fetch; "generally ignores robots.txt rules"; not for training) | Not officially documented | None documented | Not officially documented | Allow `PerplexityBot` to appear in results; settings independent; changes up to 24h; allow published IP ranges through WAF | None documented | None documented | No publisher citation/referral report documented (measure via own analytics referrers) |
| **Claude Search** (Anthropic) | Own search crawler + user-triggered fetch; Anthropic also refers to unnamed "search partners" for web-search results | `Claude-SearchBot` (indexes for search relevance/accuracy), `Claude-User` (user-initiated retrieval), `ClaudeBot` (training). Anthropic publishes tokens, not full UA strings | "Search partners" acknowledged in Anthropic help docs (e.g. `noindex` tells partners not to index) but **partner/index not officially named** in the docs checked | None documented | Not officially documented | Allow `Claude-SearchBot` + `Claude-User` for search visibility; Anthropic states its bots honor robots.txt (incl. `Crawl-delay`); repeat rules per subdomain | None documented | None documented (removal/blocking requests via Anthropic help/email routes, not a recrawl portal) | No publisher citation/referral report documented |
| **You.com** | Own crawl/index | `YouBot` (`Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; YouBot/1.0; +https://docs.you.com/youbot; env:prod) Chrome/X.X.X.X Safari/537.36`) | Not officially documented | None documented | Not officially documented (YouBot indexes XML/RSS content types; sitemap submission not documented) | Respects robots.txt incl. `Crawl-delay`; caches robots.txt 30 min | None documented | Email spider@you.com for recrawl/custom crawl requests (documented contact) | None documented |
| **Brave Search** (incl. AI Answers / Ask Brave) | Own independent index; crawler + opt-in Web Discovery Project signals | Own crawler but **no differentiated user-agent** — Brave states it does not advertise one, and will not crawl a page Googlebot cannot crawl. **`Bravebot` is not an officially documented token** (see §2) | None — Brave's own index (Brave sells API access to it; Brave names AI labs among API users, which is Brave's claim, not a publisher control) | URL submit / re-fetch form — https://search.brave.com/submit-url (documented purpose: re-fetch updated pages and report gone pages; new-URL submission not officially described) | Not officially documented (no sitemap submission route documented) | No Brave-specific robots.txt token; Googlebot rules effectively govern crawlability; robots.txt is **not** used to prevent indexing — use `noindex` meta to delist, then request re-fetch | None (no Search Console equivalent documented) | Submit-url form to request re-fetch | None documented |
| **DuckDuckGo** (incl. Search Assist / Duck.ai) | Traditional links/images **largely sourced from Bing**; own crawlers + many indexes for Instant Answers; real-time fetch for AI answers | `DuckDuckBot` (`DuckDuckBot/1.1; (+http://duckduckgo.com/duckduckbot.html)`), `DuckAssistBot` (`DuckAssistBot/1.2; (+http://duckduckgo.com/duckassistbot.html)` — real-time crawl for AI-assisted answers; data stated not used to train AI models) | **Bing** (officially stated: traditional links/images largely from Bing) | None documented (get into Bing instead) | Not officially documented for DuckDuckGo itself (Bing sitemap route applies upstream) | Allow `DuckDuckBot` and `DuckAssistBot`; DuckAssistBot opt-out via robots.txt takes effect ~72h per DuckDuckGo help reporting; blocking DuckAssistBot does not affect organic rankings | None documented | None documented | None documented |
| **Mistral Le Chat** (now "Vibe" in Mistral docs) | Own search index crawl + user-triggered fetch | `MistralAI-Index` (automated indexing for Mistral search; not for training), `MistralAI-User` (user actions in Vibe; not automatic crawling, not training), `MistralAI-Training` (training datasets; not search/live queries). Full UAs e.g. `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-Index/1.0; +https://docs.mistral.ai/robots)` | Not officially documented in Mistral's crawler docs (a 2025 Brave–Mistral Search API arrangement was announced by Brave; Mistral's current source mix is not documented — do not assume Brave-only or Mistral-only) | None documented | Not officially documented | Manage via the three robots.txt tokens above | None documented | None documented | None documented |
| **Grok** (xAI) | Real-time web search + public X posts (per xAI/X documentation of the product); retrieval mechanism for publishers **not officially documented** | **None documented** — xAI publishes no crawler name, UA token, IP list, or robots.txt statement for Grok (checked Dec 2026). `GrokBot` / `xAI-SearchBot` circulate in third-party registries only — unverified | Not officially documented | None | Not officially documented | No documented Grok-specific rule possible; only the `*` group could apply to an unnamed fetcher that honours robots.txt (unknown) | None | None documented | None documented (no documented referrer/UTM) |
| **Meta AI** | Own web index for Meta AI search/citations; separate training crawl; user-initiated fetch | `meta-webindexer` (Meta AI search quality; allowing it "helps us cite and link to your content in Meta AI's responses"; UA `meta-webindexer/1.1`), `meta-externalagent` (training foundation models + direct indexing; `meta-externalagent/1.1`), `meta-externalfetcher` (user-requested link fetch; may bypass robots.txt), `facebookexternalhit` (link previews; `facebookexternalhit/1.1`). Tokens are lowercase in Meta's docs; matching is case-insensitive. *Meta page returned 403 to direct fetch; wording via search excerpts of the official page — re-verify live before relying on exact strings* | Not officially documented | None documented | Not officially documented | Per-crawler robots.txt groups; Meta crawlers may cache robots.txt up to 24h | None documented | None documented | None documented |

### Sources for §1
- OpenAI crawlers: https://developers.openai.com/api/docs/bots
- Google generative AI controls: https://developers.google.com/search/docs/fundamentals/gen-ai-controls
- Google AI features guide: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google attribution/factuality: https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality
- Bing Webmaster Guidelines (Copilot = same foundation): https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a (fetch blocked by policy; quoted via search excerpts)
- Perplexity crawlers: https://docs.perplexity.ai/guides/bots
- Anthropic crawlers: https://support.claude.com/en/articles/8896518-claudebot
- YouBot: https://you.com/docs/youbot
- Brave Search API / crawler statement: https://brave.com/search/api/ ; submit form: https://search.brave.com/submit-url ; not-found/re-fetch: https://search.brave.com/help/not-found
- DuckDuckGo sources/help (via search excerpts quoting duckduckgo.com help pages): traditional links largely from Bing; DuckDuckBot/DuckAssistBot pages under duckduckgo.com help
- Mistral crawlers: https://docs.mistral.ai/robots
- Meta web crawlers: https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers (403 on direct fetch; see flag in table)
- xAI: no crawler documentation found in xAI developer docs / X help as of Dec 2026 (absence verified by search; Grok web-search/citations are documented only from the developer/API side)


---

## 2. Crawler permission matrix (candidate UA verification)

Recommendation baseline: personal portfolio wanting **maximum discoverability**, consistent with the existing stance of already allowing training crawlers (GPTBot, Google-Extended, CCBot). "Allow" below therefore includes training crawlers unless the token is unverified or the crawl has no plausible visibility upside and a real licensing downside — those cases are called out explicitly.

| Candidate token | Verified in official docs? (source) | Purpose | Visibility implication | Training implication | Recommend allow? | Privacy / licensing note |
|---|---|---|---|---|---|---|
| `Claude-SearchBot` | ✅ Anthropic — https://support.claude.com/en/articles/8896518-claudebot | Search index (relevance/accuracy of Claude search) | Disabling "prevents indexing for search optimization; may reduce visibility and accuracy in user search results" | Not stated as training; Anthropic does not say search-index content is excluded from training | **Yes — add** | Public pages only; no licensing programme documented |
| `Claude-User` | ✅ Anthropic — same URL | User-triggered fetch | Disabling prevents retrieval for user queries; may reduce visibility in user-directed search | Not stated as training | **Yes — add** | Fetches at a user's direction; Anthropic states bots honor robots.txt |
| `Perplexity-User` | ✅ Perplexity — https://docs.perplexity.ai/guides/bots | User-triggered fetch | May visit + link page in answer | Explicitly not for crawling/training foundation models | **Yes — add** (note: "generally ignores robots.txt", so the allow is declarative; real control is WAF/IP) | Published IP list for WAF allowlisting |
| `meta-externalagent` | ✅ Meta — https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers (403 on fetch; via official-page excerpts) | Training foundation AI models + direct product indexing | Indirect (model knowledge/product indexing, not Meta AI citations — that's meta-webindexer) | **Yes — training** | **Yes — add** (consistent with GPTBot/Google-Extended/CCBot stance) | Training use is the point; no opt-in licensing/payment documented for a portfolio site |
| `meta-webindexer` | ✅ Meta — same URL | Search index for Meta AI | Allowing "helps us cite and link to your content in Meta AI's responses" — the single most important Meta token for citations | Not described as training (separate from meta-externalagent) | **Yes — add** | — |
| `YouBot` | ✅ You.com — https://you.com/docs/youbot | Search index | Powers You.com search results | Not documented either way | **Yes — add** | Verifiable via Web Bot Auth / reverse DNS / 68.67.112.0/24 |
| `Applebot` | ✅ Apple — https://support.apple.com/en-am/119829 | Search index (Spotlight, Siri, Safari) + AI-answer context | Enabling allows content in Apple search results; data may provide context/links in Siri/Search AI answers | Applebot-crawled data *may* train Apple foundation models unless Applebot-Extended disallowed | **Yes — add** | Falls back to Googlebot rules if Applebot not named; does not follow crawl-delay |
| `Applebot-Extended` | ✅ Apple — same URL | **Not a crawler** — robots.txt token governing training use of Applebot data | None: disallowing it does not remove pages from search; not a ranking signal | Disallow = opt out of foundation-model training; allow = content may train Apple models | **Yes — add as Allow** (consistent with training-allowed stance; explicitly allowing documents intent) | Same pattern as Google-Extended |
| `DuckDuckBot` | ✅ DuckDuckGo help (duckduckgo.com) | Own crawler supporting results/Instant Answers | Supports DuckDuckGo results; main links still largely Bing | Not documented as training | **Yes — add** | Respects robots.txt per DuckDuckGo |
| `Bravebot` | ❌ **Not officially documented.** Brave states its crawler "does not advertise a differentiated user agent" and follows Googlebot crawlability — https://brave.com/search/api/ . `Bravebot/1.0` strings appear in third-party bot lists / observed fetches after submit-url use, but Brave's own crawler documentation does not name this token | (Claimed: Brave index/AI fetch) | A `Bravebot` group is not the control Brave describes; Googlebot allow already covers Brave | Unknown | **No — do not add** (unverified token; harmless but misleading — it implies a control that Brave does not document) | If Bravebot fetches are seen in logs, that's observation, not documentation |
| `Amazonbot` | ✅ Amazon — https://developer.amazon.com/zh/docs/amazonbot/amazonbot.html | Product/service improvement; may train Amazon AI models | Indirect; allowing may make site eligible for Amazon Content Partners benefits | **Yes — may train** | **Yes — add** (consistent stance). Also add its siblings below in §3 | `noarchive` meta = per-page training opt-out if ever wanted; no crawl-delay support |
| `cohere-ai` | ❌ **Not officially documented.** Cohere states it does not currently use bots/user agents to crawl for foundation-model training; its crawler table is N/A and the only token in its docs is the example `Coherebot` — https://docs.cohere.com/docs/cohere-web-crawlers | Unknown (third-party registries claim user-fetch/training) | Unknown | Cohere says no training crawling at this time | **No — do not add** `cohere-ai` (unverified). `Coherebot` is only an opt-out *example* for a hypothetical future bot — also not added | Adding unverified tokens creates false confidence; revisit if Cohere publishes a real bot |
| `Diffbot` | ✅ Diffbot — https://www.diffbot.com/docs/crawl/faq/robots-txt | General proactive crawling for Diffbot search/Knowledge Graph; **"not used for AI training"** per Diffbot (generative foundation models) | Websites can be "discovered and cited from the Diffbot Knowledge Graph and web search services" — i.e. visibility via Diffbot's commercial customers/agents, not a consumer search engine | Not foundation-model training per Diffbot; but structured data is sold/licensed to customers | **Yes — add** (max discoverability; note licensing note) | **Licensing caveat:** your public facts (name, role, services) may be structured into a commercial Knowledge Graph sold to third parties. For a portfolio that *wants* to be found/recommended, that's arguably a feature; it is not a citation-with-link channel you can measure. Customer Extract/Crawl jobs can use custom UAs and can disable robots adherence — a Diffbot rule does not cover every Diffbot-platform fetch |
| `ImagesiftBot` | ✅ Hive/ImageSift — https://imagesift.com/about (via search excerpts quoting the official page) | Collects publicly available images + host URL, page text, alt text into a similar-image / web-intelligence index | No consumer citation channel; reverse-image-search index sold as web-intelligence products | Training not mentioned in Hive's page | **Optional — add only if image discoverability is wanted.** Recommended **yes** under pure max-discoverability, with the caveat → | **Privacy/licensing caveat:** portfolio photos/headshots would be indexed for similar-image search by Hive's customers (moderation/web-intelligence). No traffic or citation comes back. If personal-photo indexing is a concern, this is the one to skip — it is the weakest visibility upside in the list. Note fallback: with no ImagesiftBot group it follows Googlebot rules, so it is *already* effectively allowed today; adding an explicit Allow changes nothing, adding Disallow would be the only meaningful change |
| `FacebookBot` | ❌ **Not in Meta's current crawler documentation** (legacy token; Meta's current list is facebookexternalhit, meta-webindexer, meta-externalagent, meta-externalfetcher, meta-externalads) | Unclear/legacy (third parties disagree: previews vs training vs speech) | Unknown | Unknown | **No — do not add.** Add `facebookexternalhit` instead (verified, §3) | Legacy-token rules may do nothing |
| `Twitterbot` | ✅ Token documented in X Cards troubleshooting documentation (https://developer.x.com/en/docs/x-for-websites/cards/guides/troubleshooting-cards — note: X developer docs have been reorganised/redirecting; token + robots.txt behaviour quoted from that guide) | Social link-preview / Card fetch | Blocking = no Card preview when links are shared on X | Not training | **Yes — add** (social-preview group) | Respects robots.txt per X guide |
| `LinkedInBot` | ⚠️ **Not officially documented by LinkedIn** — LinkedIn's sharing guidance covers Open Graph tags but does not publish the bot UA; `LinkedInBot/1.0 …` strings come from community/observed traffic | Social link-preview fetch (observed) | Previews on LinkedIn shares (observed behaviour) | Not training | **Add with flag** — widely observed real fetcher, allow is harmless and protects previews if a future blanket block is added; but it is *observed*, not *documented*. Listed separately in §3 so it can be dropped if strict verified-only is preferred | No official verification method published |
| `YandexBot` | ✅ Yandex — https://yandex.com/support/search/robots/agent.html and https://yandex.com/support/webmaster/en/robot-workings/user-agent | Main Yandex search indexing robot | Yandex search visibility (also IndexNow participant — see §4) | Not documented as AI training | **Yes — add** | Verify by reverse DNS (*.yandex.ru/.net/.com), not UA alone |
| `Baiduspider` | ✅ Baidu — http://help.baidu.com/question?prod_id=99&class=0&id=3001 | Baidu search index crawler | Baidu search visibility; blocking Baiduspider blocks all Baidu UAs | Not documented as AI training | **Yes — add** | Baidu states it follows robots.txt (exceptions: Baiduspider-cpro / Baiduspider-ads under customer agreements, not index-building); verify by reverse DNS (*.baidu.com/.baidu.jp) |

**Also verified during research (not in candidate list, included in §3):** `DuckAssistBot` (DuckDuckGo AI answers), `MistralAI-Index` / `MistralAI-User` / `MistralAI-Training` (https://docs.mistral.ai/robots), `Amzn-SearchBot` / `Amzn-User` (Amazon; search/Alexa eligibility + user fetch, neither for generative training), `meta-externalfetcher` (Meta user fetch), `facebookexternalhit` (Meta link previews).


---

## 3. Exact UA strings to ADD to robots.txt (verified only)

Reminder: `User-agent: * Allow: /` already permits all of these today. These explicit groups future-proof the permission (e.g. if a blanket AI-bot block or WAF rule is ever added, named allows document intent; several crawlers follow their named group *instead of* `*`). Each group must repeat any path rules that should apply to that bot, because a named group replaces `*` for that crawler.

### Search / index crawlers
```
User-agent: Claude-SearchBot
Allow: /

User-agent: meta-webindexer
Allow: /

User-agent: YouBot
Allow: /

User-agent: Applebot
Allow: /

User-agent: DuckDuckBot
Allow: /

User-agent: DuckAssistBot
Allow: /

User-agent: MistralAI-Index
Allow: /

User-agent: Amzn-SearchBot
Allow: /

User-agent: Diffbot
Allow: /

User-agent: YandexBot
Allow: /

User-agent: Baiduspider
Allow: /
```

### User-triggered fetchers
```
User-agent: Claude-User
Allow: /

User-agent: Perplexity-User
Allow: /

User-agent: MistralAI-User
Allow: /

User-agent: Amzn-User
Allow: /

User-agent: meta-externalfetcher
Allow: /
```
(Perplexity-User, Amzn-User and meta-externalfetcher may not follow robots.txt because the fetch is user-initiated — the Allow is declarative; do not rely on robots.txt to *block* these, use WAF/IP rules if that is ever wanted.)

### Training / training-governance tokens
```
User-agent: meta-externalagent
Allow: /

User-agent: MistralAI-Training
Allow: /

User-agent: Amazonbot
Allow: /

User-agent: Applebot-Extended
Allow: /
```
(`Applebot-Extended` and the already-present `Google-Extended` are governance tokens, not crawlers; explicit Allow records the training-permitted stance.)

### Social-preview fetchers
```
User-agent: facebookexternalhit
Allow: /

User-agent: Twitterbot
Allow: /
```

### Optional / flagged (decide consciously)
```
# Observed real fetcher, but NOT documented by LinkedIn — include only if
# observed-but-undocumented is acceptable:
User-agent: LinkedInBot
Allow: /

# Verified, but indexes portfolio images into Hive's commercial
# similar-image index with no citation/traffic return. Already effectively
# allowed via its Googlebot fallback. Add Allow for explicitness, or
# Disallow if personal-photo indexing is unwanted:
User-agent: ImagesiftBot
Allow: /
```

### Explicitly do NOT add (unverified / legacy)
- `Bravebot` — not documented by Brave; Brave follows Googlebot crawlability.
- `cohere-ai` (and `cohere-training-data-crawler`) — not documented by Cohere; Cohere says no training crawler at this time.
- `FacebookBot` — legacy, absent from Meta's current crawler list; use `facebookexternalhit`.
- `GrokBot` / `xAI-SearchBot` — no xAI documentation; third-party registry names only.
- `anthropic-ai` (already present) — legacy Anthropic token; current docs list ClaudeBot/Claude-SearchBot/Claude-User. Harmless to keep, but do not rely on it.

---

## 4. IndexNow — official facts

Sources: https://www.indexnow.org/en_gb/documentation and https://www.indexnow.org/faq (home: https://www.indexnow.org/)

- **What it is:** an open protocol to notify participating search engines that a URL was added, updated, or deleted. Submitting to **one** participating endpoint shares the submission with **all** participating engines. Submission does **not** guarantee crawling or indexing — the engine still applies crawl quota/scheduling/quality checks; HTTP 200 only means the URL was received. Submitted URLs count toward crawl quota; avoid resubmitting the same URL repeatedly (FAQ suggests waiting at least ~5 minutes between updates).
- **Global endpoint:** `https://api.indexnow.org/indexnow`
- **Per-engine endpoints (submit to only one):**
  - Amazon: `https://indexnow.amazonbot.amazon/indexnow`
  - Bing: `https://www.bing.com/indexnow`
  - Naver: `https://searchadvisor.naver.com/indexnow`
  - Seznam.cz: `https://search.seznam.cz/indexnow`
  - Yandex: `https://yandex.com/indexnow`
  - Yep: `https://indexnow.yep.com/indexnow`
- **Participating engines:** Microsoft Bing, Naver, Seznam.cz, Yandex, Yep (named on indexnow.org home), plus Amazon (named in the FAQ endpoint list). **Google does not participate** — IndexNow does nothing for Google Search / AI Overviews / Gemini; use Search Console there. Practical value for abrarhashmi.cv: faster Bing indexing → Copilot citations, and DuckDuckGo (largely Bing-sourced links).
- **Key requirements:** you generate the key yourself (no account/registration). Length **8–128 characters**; allowed characters **a–z, A–Z, 0–9, and dash (-)**. (The documentation page also calls them "hexadecimal characters" while listing the wider charset above — follow the explicit charset/length rule; a GUID/UUID-style key satisfies both readings.)
- **Key file:** UTF-8 text file named `{your-key}.txt` containing exactly the key, hosted at the **root of the host** (recommended; e.g. `https://abrarhashmi.cv/{your-key}.txt`), publicly accessible. Alternative: host it elsewhere on the same host and pass `keyLocation`; in that case the key only covers URLs under that file's path prefix. Engines fetch the key file to verify ownership; only you and the engines should know the key/location.
- **Single URL — GET:**
  ```
  https://api.indexnow.org/indexnow?url={url-encoded-changed-url}&key={your-key}
  ```
  The submitted URL must be URL-escaped/encoded per RFC 3986 (optional `&keyLocation={url}` if the key file is not at root).
- **Multiple URLs — POST JSON** (up to **10,000 URLs** per request, http/https may mix):
  ```
  POST /indexnow HTTP/1.1
  Host: api.indexnow.org
  Content-Type: application/json; charset=utf-8

  {
    "host": "abrarhashmi.cv",
    "key": "{your-key}",
    "keyLocation": "https://abrarhashmi.cv/{your-key}.txt",
    "urlList": [
      "https://abrarhashmi.cv/",
      "https://abrarhashmi.cv/example-page"
    ]
  }
  ```
  (`keyLocation` only needed for non-root key files.)
- **Response codes:**
  | Code | Meaning |
  |---|---|
  | 200 OK | URL(s) submitted successfully (received — not a guarantee of indexing) |
  | 202 Accepted | URL received; IndexNow key validation pending (typical on first request with a new key; later requests typically 200) |
  | 400 Bad Request | Invalid format |
  | 403 Forbidden | Key not valid — key file not found, or file found but key not in the file |
  | 422 Unprocessable Entity | URLs don't belong to the host, or key doesn't match the protocol schema |
  | 429 Too Many Requests | Too many requests (potential spam) |
- **Use with sitemaps:** IndexNow complements, not replaces, a sitemap — sitemap = full inventory for ongoing discovery; IndexNow = immediate notification for added/updated/deleted URLs.

---

## 5. Documented vs recommendation vs experimental vs myth

**Officially documented (act on these):**
- Separate search / user-fetch / training tokens per operator (OpenAI, Anthropic, Perplexity, Mistral, Meta, Amazon) — visibility and training are independently controllable.
- Google AI Overviews/AI Mode eligibility = indexed + snippet-eligible + included in Search generative AI features; `Google-Extended` does not control them; no llms.txt/special markup/chunking required (Google says so explicitly).
- Copilot visibility = Bing index visibility; Bing Webmaster Tools AI Performance reports Copilot citations.
- Brave has no publisher-facing UA token; Googlebot crawlability + `noindex` are its documented controls; submit-url form exists for re-fetch.
- DuckDuckGo traditional links largely come from Bing; DuckAssistBot is its AI-answer fetcher and its data is stated not to train models.
- IndexNow facts in §4, including that Google is not a participant and 200 ≠ indexed.
- User-triggered fetchers (ChatGPT-User, Perplexity-User, Amzn-User, meta-externalfetcher) may ignore robots.txt — robots.txt is not a reliable block for them.

**Industry recommendation (sensible, not operator-guaranteed):**
- Explicit Allow groups for every verified crawler (§3) even when `*` already allows — future-proofing and WAF allowlisting by published IP ranges.
- Verify in Google Search Console + Bing Webmaster Tools, submit sitemap to both, add IndexNow for Bing/Copilot/DuckDuckGo freshness.
- Measure AI referrals in analytics (referrer domains + `utm_source=chatgpt.com` where present) alongside Search Console generative AI reports and Bing AI Performance.
- Keep key facts (name, role, location, services) in crawlable HTML text, not only in images/JS — every operator's docs assume publicly accessible, crawlable content.

**Experimental / evolving (watch, don't build on):**
- Anthropic's IETF aipref "no AI training" machine-readable signal (rolling out since 30 Oct 2026; ClaudeBot named rules take priority).
- Microsoft's separate AI training/grounding preferences announced for Bing (future effective dates reported) — re-check Bing docs before implementing.
- Search Console generative AI reports / API scope and Bing AI Performance — new in 2026, definitions may change.
- `utm_source=chatgpt.com` — documented in an OpenAI FAQ reported retired; observed behaviour may continue without a documented commitment.

**Myth / unverified (do not act on):**
- `Bravebot`, `cohere-ai`, `FacebookBot`, `GrokBot`/`xAI-SearchBot` as documented robots.txt controls — none is documented by its operator (§2).
- "Block Google-Extended to leave AI Overviews" — false per Google; use Search Console generative AI control / snippet controls.
- "llms.txt is required for Google AI features" — Google explicitly says it doesn't use such files for Search.
- "IndexNow submits to Google / guarantees indexing" — false on both counts.
- "A publisher portal/dashboard exists for ChatGPT, Perplexity, Claude, Meta AI, Grok, Mistral, You.com, Brave, or DuckDuckGo" — none documented as of 13 Dec 2026; anyone selling submission to these is selling something the operators do not offer.
- "Allowing a training crawler guarantees citation" (or vice versa) — operators document these as independent systems.

---

*Research only — no code, robots.txt, account, or outreach changes were made. Re-verify Meta's crawler page and Bing's guidelines live (both blocked direct fetch during research) before implementing §3.*
