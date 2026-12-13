# AI Search / LLM Discovery / GEO / AEO Report — abrarhashmi.cv (13 Dec 2026)

Universal layer on top of `SEO-REPORT-2026-12-13.md` (same day). Additive only:
existing design, animations, swarm, hero and layout untouched. No rankings,
indexing or AI citations are promised. Classifications: COMPLETED / VERIFIED /
PENDING AUTHORIZATION / ACCOUNT ACCESS REQUIRED / NOT AVAILABLE /
NOT RELEVANT / EXPERIMENTAL.

Research detail files (official-docs sourced, URLs cited inside):
- `ai-search-research/platform-crawler-matrix.md` (269 lines)
- `ai-search-research/directory-entity-database.md` (134 lines, 24 entries)
- `ai-search-research/visibility-baseline-geo-audit.md` (212 lines)

## 1. Initial audit — COMPLETED
Site category: personal portfolio / professional CV of a digital creator
(Abrar Hashmi, Founder, Abrar Hashmi Studios, Lahore, Pakistan), React SPA on
Vercel with crawlable static snapshot, canonical, schema, FAQ, robots/sitemap/
llms.txt shipped earlier today. Gaps found by this layer: several verified AI
crawlers not explicitly named in robots.txt; no IndexNow; no llms-full.txt;
FAQ missing disambiguation/where-based/hire/pricing/education/languages
answers; domain not yet indexed (`site:abrarhashmi.cv` no results).

## 2. AI platform research matrix — COMPLETED
13 platforms researched from official docs (detail in platform file).
Only Google (Search Console, incl. generative-AI reporting) and Microsoft/Bing
(Bing Webmaster Tools + AI Performance citation report) offer publisher
portals/dashboards/measurement. ChatGPT Search, Perplexity, Claude, You.com,
Brave, DuckDuckGo, Mistral, Grok, Meta AI: no submission portal, no dashboard,
no documented recrawl mechanism — discovery is crawler/index-based
(exceptions: Brave submit-url re-fetch form; You.com spider@you.com recrawl
contact). Mechanics: AI Overviews/AI Mode/Gemini = Google index + Googlebot
(Google-Extended does NOT control Overviews/Mode); Copilot = Bing index +
Bingbot (no Copilot crawler); DuckDuckGo largely Bing + DuckDuckBot/
DuckAssistBot; Mistral documents MistralAI-Index/User/Training; Grok/xAI
documents no crawler. No portals/endpoints/crawler names invented;
undocumented items marked as such. Documented vs industry vs experimental vs
myth distinguished in the research file (e.g. llms.txt = supplementary,
not a Google ranking factor; "submit to ChatGPT/Perplexity" portals = myth).

## 3. Verified crawler permission matrix — COMPLETED
Search/index, user-triggered fetch, training/governance and social-preview
crawlers separated in robots.txt comments and the research file. Owner stance
kept: maximum discoverability — training crawlers (GPTBot, Google-Extended,
CCBot, ClaudeBot, meta-externalagent, MistralAI-Training, Amazonbot,
Applebot-Extended) remain allowed; this is the owner's preference to revisit
if content-licensing concerns arise. Unverified names deliberately NOT added:
Bravebot (Brave has no differentiated UA; follows Googlebot rules), cohere-ai,
FacebookBot (legacy), GrokBot/xAI-SearchBot. LinkedInBot observed-but-
undocumented — not added. ImagesiftBot verified but commercial image indexing
with no citation return — not added.

## 4. robots.txt — COMPLETED + VERIFIED live
Upgraded from 11 to 33 User-agent groups, all `Allow: /`, grouped:
search/index (Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot,
PerplexityBot, meta-webindexer, YouBot, Applebot, DuckDuckBot, DuckAssistBot,
MistralAI-Index, Amzn-SearchBot, Diffbot, YandexBot, Baiduspider);
user-fetch (ChatGPT-User, Claude-User, Perplexity-User, MistralAI-User,
Amzn-User, meta-externalfetcher); training (GPTBot, ClaudeBot, anthropic-ai,
Google-Extended, CCBot, meta-externalagent, MistralAI-Training, Amazonbot,
Applebot-Extended); social preview (facebookexternalhit, Twitterbot).
Sitemap line kept. Live 200; bot-UA curl checks (GPTBot, Claude-SearchBot,
PerplexityBot, meta-webindexer, Applebot) all HTTP 200 — no WAF/bot block.

## 5. Sitemap — VERIFIED (existing)
`sitemap.xml` homepage only (honest for one-page site), lastmod 2026-12-13,
live 200, referenced from robots.txt.

## 6. Search engine submission status
- Google Search Console — **COMPLETED / VERIFIED** (13 Dec ~10:52 PKT):
  domain property `sc-domain:abrarhashmi.cv` ownership auto-verified on
  theteamhashmi@gmail.com; TXT record added at ola.cv `@` (existing A/CNAME
  untouched); sitemap `https://abrarhashmi.cv/sitemap.xml` submitted,
  Status **Success**, Discovered pages **1**; URL Inspection: homepage not
  yet on Google; **Request Indexing done** (priority crawl queue).
  Indexing itself NOT yet confirmed — submitted/requested only.
- Bing Webmaster Tools — **COMPLETED** (13 Dec): signed in via Google
  theteamhashmi@gmail.com; imported only abrarhashmi.cv from GSC
  (abrarseries.cv unchecked); sitemap submitted successfully, **0 errors /
  0 warnings**, Status **Processing**.
- **IndexNow — COMPLETED + VERIFIED:** key file hosted at site root
  (`/tRr8xt8TiPb8TSEvtG20l0LKRyJBtRN3.txt`, live 200, exact key content);
  POST to `https://api.indexnow.org/indexnow` with homepage, sitemap,
  llms.txt, llms-full.txt returned **HTTP 202** (key validation pending),
  repeat homepage submission returned **HTTP 200** (received; ≠ indexed).
  Participating engines (Bing/Yandex/Naver/Seznam/Yep/Amazon) share the
  submission; Google does not participate in IndexNow.
- Brave re-fetch + Yandex Webmaster: **PENDING AUTHORIZATION** (free, in
  directory plan; Brave has no webmaster console/sitemap upload).

## 7. LLM directory research database — COMPLETED
24 entries with official URLs, eligibility, cost, priority, classification
(detail in directory file). Summary: DIRECT SUBMISSION — Brave re-fetch,
Yandex, IndexNow (done), Clutch free Basic, DesignRush free (vetted),
GoodFirms (eligibility likely not met). ACCOUNT/PROFILE CREATION — Behance,
Contra, Medium, Crunchbase, Dribbble (approval-gated), Peerlist, Sortlist,
ArtStation, Fiverr/Upwork (income channels, weak entity value), Wellfound
(candidate only). THIRD-PARTY INDEXING — FindGlocal (already lists the studio
under Bangla Gogera, Okara / Photography — contradicts Lahore positioning,
needs correction). NOT CURRENTLY AVAILABLE — Wikidata (no sitelink, no
serious independent references; do not create, earn press first), Google
Business Profile + Bing Places (online-only business ineligible; no
virtual-office workaround). NOT RELEVANT — Product Hunt, Cargo, Readymag
(duplicate portfolios split entity signals). Spam link farms, paid
backlink/Wikidata/Knowledge-Panel gigs and fake reviews explicitly excluded.

## 8. Completed directory submissions — COMPLETED (IndexNow only)
IndexNow submission above. No other submissions made, no accounts created,
no outreach sent (by design — authorization required).

## 9. Pending account-based submissions — PENDING AUTHORIZATION
Top priorities: (1) Brave re-fetch + Yandex Webmaster; (2) Behance + Contra
profiles with 3–5 real projects + website link (top new sameAs candidates);
(3) Medium + first genuine articles; (4) Clutch free Basic + real client
reviews (not paid tiers); (5) Crunchbase person+organization (factual) +
FindGlocal correction. Peerlist fast follow.

## 10. Entity SEO — COMPLETED (on-site) / PENDING AUTHORIZATION (off-site)
Name + Founder + Abrar Hashmi Studios + Lahore + abrarhashmi.cv repeated
identically across title, H1, schema, FAQ, llms.txt/llms-full.txt. New FAQ
disambiguation answer explicitly separates him from the diplomat Abrar H.
Hashmi and the Agile Brains founder. Verbatim entity-consistency block for
every profile is in the directory file. Off-site corroboration (profile bio
links, FindGlocal fix, client footer credits) remains the critical path.

## 11. Schema.org — VERIFIED (existing, FAQ extended)
JSON-LD @graph ProfilePage/Person/Organization/WebSite/FAQPage/BreadcrumbList
parse-validated; FAQPage now 13 Q&A, word-identical to visible FAQ and static
snapshot. sameAs = 10 verified profiles only.

## 12. GEO / AEO improvements — COMPLETED
Six additive FAQ answers (visible + snapshot + schema, identical): not-the-
diplomat/Agile disambiguation, where based, how to hire, pricing (honest
no-fixed-price, prevents AI importing other Abrars' rates), education +
certificates (honest no-degree wording), languages. `llms-full.txt` created
(identity, disambiguation, services, skills, career, certificates, education,
selected projects, tools, FAQ, links, contact, preferred citation line,
dated 2026-12-13); `llms.txt` dated + full-version link added. Both factual,
no private data, supplementary only — not presented as ranking factors.
RSS/Atom: **NOT RELEVANT** for a single-page portfolio with no dated content
stream; revisit if case studies/blog ship.

## 13. Off-page authority strategy — COMPLETED as plan / PENDING AUTHORIZATION
Ethical only (directory file): owned-profile links, Behance/Contra/Medium/
Clutch/Crunchbase, FindGlocal correction, client footer credits, genuine
editorial/interview/guest opportunities. Two outreach drafts prepared, marked
DRAFT — DO NOT SEND.

## 14. Forum / community opportunities — COMPLETED as plan
Reddit/Quora/professional communities: genuine-contribution rules only, no
spam or artificial promotion (directory file).

## 15. Technical performance — VERIFIED
Build exit 0. Headless Chromium render: 13 FAQ items, 27 images in DOM,
disambiguation answer present. Live curl: home 200 (29,334 B, cache-bust
`?v=20261213-ai1`), robots/sitemap/llms/llms-full/IndexNow key/favicon/
og-cover all 200. Design/animations/swarm code paths untouched (FAQ items
are data-driven; swarm phase counting is dynamic). Full Playwright
desktop+mobile + swarm run was verified earlier today on the same design;
this layer changed only FAQ data + root text files.

## 16. AI visibility baseline — COMPLETED (13 Dec 2026)
Search-based baseline, 9 brand queries (detail in visibility file):
abrarhashmi.cv present in **0/9**, including exact-domain and `site:` queries
— not yet indexed, so zero is the expected starting line. Bare name owned by
the diplomat and Agile Brains founder; "Abrar Hashmi Studios" is the most
winnable query (FindGlocal listing + client footer credit already trace to
him, no description). No accurate third-party description of the Lahore
creator exists yet. Monitoring: 30/60/90-day framework with GSC/Bing metrics,
cadence, success signals, recording template and exact 13-prompt AI
spot-check set (ChatGPT/Perplexity/Gemini/Copilot) in the visibility file.
No private LLM data claimed; model memory ≠ live discoverability.

## 17. Remaining blockers
- Indexation pending: GSC verified + sitemap Success + indexing requested,
  Bing sitemap Processing — homepage not yet on Google at last check.
  Monitor `site:abrarhashmi.cv` and GSC coverage.
- **PENDING AUTHORIZATION:** Brave/Yandex, Behance/Contra/Medium/Clutch/
  Crunchbase profiles, FindGlocal correction, profile bio links, outreach.
- **NOT AVAILABLE:** Wikidata, Google Business Profile, Bing Places
  (eligibility), submission portals for ChatGPT/Perplexity/Claude/Gemini/
  Copilot/Grok/Meta AI (do not exist).
- **EXPERIMENTAL:** llms.txt/llms-full.txt consumer uptake; AI citation
  measurement beyond Bing AI Performance / GSC generative reports.
- Correct YouTube handle still needed to restore that sameAs link.
- Individual Facebook page URLs still missing (7 cards share one link).

## 18. 90-day roadmap — COMPLETED as plan
Days 1–7: GSC/Bing verified, sitemap submitted, indexing requested (done 13 Dec), Brave
re-fetch, Yandex, profile bio links, FindGlocal correction; confirm
`site:abrarhashmi.cv` returns homepage. Days 8–30: Behance/Contra/Medium/
Peerlist profiles live with identical entity wording, Clutch free + real
reviews, Crunchbase, client footer credits, first AI spot-check vs baseline.
Days 31–60: genuine articles/case-study material, FAQ refined only from real
GSC queries, CV PDF at stable URL if available, second spot-check.
Days 61–90: editorial/interview/guest outreach (authorized only), directory
review, GSC/Bing query + AI Performance review, title/FAQ iteration,
quarterly llms/FAQ date refresh.
