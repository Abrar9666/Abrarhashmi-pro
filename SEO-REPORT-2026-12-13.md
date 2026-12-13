# SEO / AEO / GEO Report — abrarhashmi.cv (13 Dec 2026)

Implemented, deployed and validated. Additive only: existing animations, swarm
(24 cursors, BUILDING intro, Skip), black-glass design, hero, sections and
socials grid were not redesigned or disturbed. No ranking is promised —
indexing and ranking depend on Google/Bing/AI crawlers and off-page signals.

## Audit summary (what was wrong)

- C1 SPA raw HTML was 2,304 B with almost no crawlable content.
- C2 No canonical; `/`, `/index.html` and the vercel.app alias all returned 200.
- C3 `robots.txt`, `sitemap.xml`, `llms.txt` returned 404.
- C4 OG image pointed at the vercel.app domain and was a transparent portrait
  WebP; og:url/type/site_name/image dimensions/alt and Twitter title/description missing.
- C5 No JSON-LD structured data.
- C6 YouTube link `@toxic_hashmi_editx` returned 404 live (checked twice).
- I1 Heading skips (Process h2→h4, Roles h3 with no h2, h1 name only).
- I2 Empty/generic alt text on project cards and dialog.
- I3 Hero 1752×2336 / 321 KB with no srcset; missing width/height; contact portrait not lazy.
- I5 No `vercel.json`: no cache/security headers, bare 404.
- I6 ~5.9 MB unreferenced old PNG/JPG images deployed.
- I7 Nested interactive certificate button>a, headings inside buttons,
  role=listitem on buttons, certificate tabs without aria-pressed.
- I8 No robots meta, no web app manifest.

## Implemented (COMPLETED)

1. **Head metadata** — Title "Abrar Hashmi — Video Editor & Web Developer |
   Abrar Hashmi Studios" (66 chars); meta description (144 chars) pairing
   official portfolio & CV + Founder + Abrar Hashmi Studios + Lahore, Pakistan;
   canonical `https://abrarhashmi.cv/`; robots
   `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1`;
   author; hreflang en + x-default; theme-color kept.
2. **Open Graph / Twitter complete** — og:type profile, og:url, site_name,
   locale, title, description, profile first/last name; new 1200×630 JPG share
   card `Asset/img/og-cover.jpg` (code-drawn: portrait + black/crimson brand,
   name, roles, Lahore, domain) with width/height/type/alt on the
   abrarhashmi.cv domain; Twitter summary_large_image with title/description/
   image/alt. Cache-bust bumped to `?v=20261213-seo1`.
3. **Crawlable static snapshot** inside `#root` (header/nav, h1, hero text,
   selected work, about, services, skills, education/languages, certificates
   with verify links, roles, journey/CV, FAQ, contact + all social links,
   footer) in the same black styling; the interactive React portfolio replaces
   it on load. Content matches the visible site — no cloaking, no hidden
   keyword stuffing. Raw HTML now contains "Who is Abrar Hashmi", Founder,
   services and FAQ text for crawlers and AI answer engines.
4. **Visible FAQ / About AEO section** (black glass, before Contact, nav link
   "FAQ" added): Who is Abrar Hashmi? What is he known for? What is Abrar
   Hashmi Studios? Services? Skills? Where is the portfolio/CV? How to
   contact? — concise factual answers with name + role + Lahore/Pakistan +
   Studios disambiguation. The swarm builds the FAQ as its own phase
   (verified full run + Skip).
5. **JSON-LD @graph** — ProfilePage, Person (Muhammad Abrar Noor Hashmi,
   Founder jobTitle, worksFor, 9 knowsAbout skills, 5 occupations, languages,
   Lahore/Punjab/PK address, email/phone, 3 Coursera credentials with IDs and
   verify URLs, sameAs with 10 verified profiles, broken YouTube excluded),
   Organization Abrar Hashmi Studios (logo, founder, 8 service offers),
   WebSite, FAQPage (exact match with visible FAQ), BreadcrumbList.
   JSON parse validated locally.
6. **robots.txt** — allow all, with explicit Allow for Googlebot, Bingbot,
   GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, anthropic-ai,
   PerplexityBot, Google-Extended, CCBot; Sitemap line included.
   **sitemap.xml** — homepage only (honest for a one-page site), lastmod
   2026-12-13. **llms.txt** — factual identity, services, skills, career,
   certificates, education/languages, links, contact for AI crawlers.
7. **Headings** — Process h4→h3, Roles h3→h2, h1 keeps the visible name plus a
   visually-hidden role/place suffix; all with identical styling.
8. **Images** — meaningful alt text on cards/dialog/skills/roles/certificates;
   width/height on all images; hero srcset (700w/1100w/1752w WebP variants
   generated from the final portrait, `sizes` set, preload updated);
   contact portrait lazy + srcset. Visually identical.
9. **vercel.json** — immutable 1-year cache for `/Asset/*`, 30-day cache for
   favicon/icon files, 1-hour cache for robots/sitemap/llms/manifest;
   security headers (nosniff, Referrer-Policy, X-Frame-Options DENY,
   Permissions-Policy, CSP allowing self + Google Fonts only);
   `/index.html` → `/` permanent redirect; branded `404.html` with home link.
   The vercel.app alias is deliberately **not** redirected in config (it would
   risk preview deploys); the canonical tag consolidates it.
10. **Manifest** — `site.webmanifest` (name, short_name, description, icons
    512/180/32, theme/background #090909, standalone).
11. **A11y safe fixes** — certificate card is now an article (verify link no
    longer nested in a button; keyboard Enter/Space preserved, same styles),
    aria-pressed on certificate tabs, role=list/listitem removed from Roles,
    headings inside card/journey buttons converted to identically styled spans.
12. **Broken YouTube link removed** from contact grid, footer and schema
    sameAs (404 live). Supply the correct handle and it can be re-added.
    The 7 Facebook page cards still share the user-supplied
    `share/17goszk982` link — left as supplied.
13. **Unreferenced images excluded from deployment** (kept in workspace):
    `abrar-portrait-new.png`, `abrar-portrait-new.webp`, `abrar-portrait.jpg`,
    `abrar-portrait.png`, `cert-adobe.png`, `cert-google.png`, `cert-ibm.png`
    (~5.9 MB), plus JS/CSS source maps.

## SERP / entity context

- `site:abrarhashmi.cv` returned no results at audit time: the domain is not
  yet indexed. On-page work above makes it indexable and unambiguous;
  indexation itself needs Search Console submission (below) and time.
- The bare name "Abrar Hashmi" is contested by other public figures
  (including a diplomat and a startup founder), so every title, heading,
  schema field and FAQ answer pairs the name with Founder / Abrar Hashmi
  Studios / role / Lahore, Pakistan for entity disambiguation.
- Winnable clusters: "Abrar Hashmi Studios", name + role ("Abrar Hashmi video
  editor", "Abrar Hashmi web developer"), "Abrar Hashmi portfolio",
  "Abrar Hashmi CV", "Who is Abrar Hashmi".

## Keyword map (natural, no stuffing)

| Page element | Target phrases |
| --- | --- |
| Title | Abrar Hashmi, Video Editor, Web Developer, Abrar Hashmi Studios |
| Meta description | official portfolio & CV, Founder, Lahore Pakistan, AI content creator |
| H1 (+ hidden suffix) | Abrar Hashmi, Founder of Abrar Hashmi Studios, AI Content Creator, Lahore |
| H2s | Selected Work / Portfolio, About Abrar Hashmi, Certificates, Roles, Journey / CV, FAQ, Contact |
| FAQ | Who is Abrar Hashmi, known for, Studios, services, skills, portfolio & CV, contact |
| Schema | Person + Organization entity, occupations, skills, credentials, sameAs |
| llms.txt / snapshot | Full factual identity for AI answer engines (GEO) |

## Off-page strategy (ethical, no spam)

- Link `https://abrarhashmi.cv/` from every owned profile: LinkedIn (website
  field + featured section), Instagram bios, TikTok bio, Facebook profile,
  Snapchat, GitHub profile README, Adobe Stock contributor page, Etsy shop
  about section. Consistent name + "Founder, Abrar Hashmi Studios" wording.
- LinkedIn: keep headline differentiated (Founder, Abrar Hashmi Studios |
  AI Content Creator & Video Editor | Lahore) and add the site as the
  portfolio link; post the launch once with the OG card.
- Directory/profile listings that are legitimate for a freelancer (e.g.
  FindGlocal and similar business/freelancer directories) with the same
  name, role, Lahore location and website — one accurate listing each, no
  bulk/spam submissions, no paid link schemes, no fake reviews.
- Client work: ask satisfied clients for a footer credit link
  ("Website by Abrar Hashmi Studios") on sites already delivered.
- Keep the 7 Facebook pages' About sections pointing to abrarhashmi.cv.
- Re-verify the correct YouTube handle, then re-add it everywhere for a
  complete sameAs entity graph.

## Content roadmap

- Add real case-study pages later only when there is genuine material
  (project, role, result, screenshots) — one URL per strong project beats
  thin pages. Each new page: unique title/description/canonical, breadcrumb
  schema, internal links from Selected Work, sitemap entry.
- A downloadable CV PDF at a stable URL (e.g. `/abrar-hashmi-cv.pdf`) once
  the CV file exists; link it from hero/journey and add to sitemap.
- Occasional genuine updates (new certificates, new work) with lastmod bumps.

## Google Search Console — exact manual steps (NEEDS ACCOUNT ACCESS)

1. Go to search.google.com/search-console, sign in with the Google account
   that should own the property.
2. Add property → **Domain** → enter `abrarhashmi.cv`.
3. Copy the DNS TXT verification record Google shows.
4. At the domain registrar (ola.cv account for abrarhashmi.cv), open DNS
   settings and add that TXT record at the root (`@`), exactly as given.
   Do not remove existing records (the site's A/CNAME records for Vercel
   must stay).
5. Back in Search Console, click Verify (DNS can take minutes to a few hours).
6. Sitemaps → enter `https://abrarhashmi.cv/sitemap.xml` → Submit.
7. URL Inspection → enter `https://abrarhashmi.cv/` → Request Indexing.
8. Optional URL-prefix property instead: only if a meta-tag token is supplied
   by the account owner, it can be added to the head in a follow-up deploy —
   no token was invented or added now.

## Bing Webmaster Tools — exact manual steps (NEEDS ACCOUNT ACCESS)

1. Go to bing.com/webmasters, sign in.
2. Choose **Import from Google Search Console** (fastest; reuses the verified
   property and sitemap), or add `https://abrarhashmi.cv/` manually and
   verify via the DNS TXT / meta tag Bing provides.
3. Confirm the sitemap `https://abrarhashmi.cv/sitemap.xml` is listed;
   submit it if not.
4. Use URL Submission for the homepage once.

## Analytics (prepare-only)

No analytics ID was invented or added. When ready: create a GA4 property (or
use Vercel Web Analytics from the Vercel dashboard — one toggle, no code ID
needed for the basic script), supply the measurement ID, and it will be added
with the CSP updated accordingly. Search Console + Bing data should come
first; they show indexing and queries without any on-page script.

## 90-day roadmap

- Days 0–7: GSC domain verification + sitemap + request indexing; Bing
  import; add site link to all owned profiles; confirm indexation with
  `site:abrarhashmi.cv`.
- Days 8–30: LinkedIn featured post; client footer credits; legitimate
  directory listings; correct YouTube handle re-added; check GSC queries for
  name+role impressions and refine FAQ wording only from real queries.
- Days 31–60: CV PDF page/file if available; first real case-study page if
  material exists; review Core Web Vitals in GSC; fix anything flagged.
- Days 61–90: second case study / certificate updates; review entity
  presence (knowledge panel eligibility is Google's decision — consistent
  sameAs + profiles are the controllable inputs); quarterly lastmod/content
  refresh.

## Classification

- **COMPLETED**: everything in "Implemented" above, deployed and validated.
- **NEEDS ACCOUNT ACCESS**: Google Search Console domain verification
  (DNS TXT at ola.cv), Bing Webmaster import/verification.
- **NEEDS MANUAL**: profile bio links, LinkedIn featured post, directory
  listings, client footer credits, supplying the correct YouTube handle.
- **RECOMMENDED LATER**: CV PDF, case-study pages, analytics ID, individual
  Facebook page URLs for the 7 page cards.
