# GEO / AI Search Readiness: techxsystems.com (audited on staging techxsystem-website-web.vercel.app, 2026-11-14)

**AI Search Readiness score: 66/100**
Citability 15/25, Structure 15/20, Multi-modal 8/15, Authority/Brand 8/20, Technical 20/20 (rounded).

## AI crawler access (app/robots.ts)
Only `User-agent: *` Allow /, Disallow /admin, /api/, /lab. No per-bot rules, so GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended, CCBot, anthropic-ai, cohere-ai are all ALLOWED by default. Sitemap points to www.techxsystems.com/sitemap.xml (correct for prod). No noindex meta on staging pages.
- LOW: Training crawlers (CCBot, anthropic-ai, cohere-ai) are also allowed. Fine if you want maximum visibility; add explicit Allow groups for the 4 search bots to document intent.

## llms.txt (app/llms.txt/route.ts): present, well-formed
Served as text/plain, built from the content store, all URLs absolute on https://www.techxsystems.com (via site.url default in lib/site.ts:7). Lists 6 services with from-prices, 9 pages, blog, contacts.
- MEDIUM (risk): URLs derive from NEXT_PUBLIC_SITE_URL. Confirm it is unset or www on the production Vercel env, otherwise llms.txt/sitemap/JSON-LD point at the vercel.app host. Staging currently outputs www correctly.
- LOW: Missing /pricing detail (levels and rates), /refunds, /terms, /shoot-guides, /services index. Add a short "Key facts" block (turnaround 10-16h, MLS-compliant, no minimum, billed monthly).

## Technical accessibility: strong
Pages are prerendered (x-nextjs-prerender: 1), full HTML with H1/H2s in raw response, so no CSR dependency. Home HTML is 325 KB (heavy but fine). CSP and headers do not block bots.

## Structured data / entity clarity
Home JSON-LD @graph: Organization (@id, logo, foundingDate 2016, email, phone, 3 PostalAddress, areaServed US/AU/GB, ContactPoint x6) + WebSite. Service pages add Service, Offer, UnitPriceSpecification, BreadcrumbList.
- HIGH: No `sameAs` anywhere in the repo or output. No LinkedIn/YouTube/Instagram/Facebook/Google Business links, so AI engines cannot tie the brand to external entities. Add sameAs once profiles exist.
- HIGH: No FAQPage schema on /faq (0 matches) or on pricing FAQ, despite Q&A content being ideal for citation.
- MEDIUM: Organization address is a bare PostalAddress array without `@type: LocalBusiness`/`ProfessionalService`, and a London "118 Pall Mall" address (a virtual-office-style address): confirm it is real and consistent with the Google profile, since NAP inconsistency hurts entity trust.
- MEDIUM: No Person/author or Review/AggregateRating markup. No visible author or dates on blog.
- LOW: Home/pricing/how-it-works lack page-specific schema (HowTo on /how-it-works, OfferCatalog on /pricing).

## Citability (passage level)
Strengths: direct answers right after question headings on /faq ("Within 10-16 hours.", "At the end of each month, only for photos we delivered."), specific prices, an AI-vs-team comparison page that matches a real query ("TechX vs AI photo editors"), "Five answers, up front" block on home.
- HIGH: FAQ answers are very short (roughly 10-30 words); ideal citation passages are 134-167 words. Expand top 6 answers to self-contained 60-150 word blocks that name "TechX Systems", the price and the turnaround.
- MEDIUM: Many H2s are slogans ("AI is fast.", "Upload tonight.", "Work out a month in seconds.") rather than question or topic headings. Add question-style H2/H3s: "How much does real estate photo editing cost?", "How long does editing take?".
- MEDIUM: Few statistics with sources (no turnaround/volume/years-of-service numbers with attribution; only "since 2016", "10 free photos"). Add a verifiable fact block (photos edited, clients, regions), real numbers only per AGENTS rule 2.
- LOW: /how-it-works step H2s are good for HowTo extraction; add duration per step.

## Multi-modal
Work gallery images are in the sitemap with image entries (good). No video/YouTube presence evidenced. Before/after images need descriptive alt text and captions (not verified in this pass).
- MEDIUM: Add a YouTube channel with before/after edits and workflow videos; YouTube mentions are the strongest AI-citation correlate (~0.74).

## Brand mentions (Wikipedia, Reddit, YouTube, LinkedIn): NOT VERIFIED
Live web search was blocked (DuckDuckGo bot-check; no search tool available), so no external presence could be confirmed. Repo has no social links. Assume weak/unknown until checked manually.
- HIGH: Create/claim LinkedIn company page, YouTube channel, Google Business Profile, Facebook/Instagram; seek Reddit (r/realtors, r/RealEstatePhotography) genuine participation; list on Clutch/Trustpilot/G2-style directories; then add all to sameAs. No Wikipedia entity is realistic yet.

## Platform scores (estimated)
- Google AI Overviews: 65 (good SSR/schema, thin FAQ passages, no FAQ schema)
- ChatGPT (Bing index + OAI-SearchBot): 62 (open access, llms.txt; weak external brand mentions)
- Perplexity: 68 (accessible, factual pricing pages; rewards direct answers)
- Bing Copilot: 62 (needs sitemap submitted to Bing Webmaster Tools / IndexNow; no external signals)

## Top 5 changes
1. Add `sameAs` + create LinkedIn/YouTube/GBP profiles (2-4 h code, ongoing off-site).
2. Add FAQPage JSON-LD to /faq and pricing FAQ (1 h).
3. Expand FAQ answers to 100-160 word self-contained passages (3-4 h copy, via copywriting skill).
4. Convert slogan H2s to question headings on /, /pricing, /how-it-works (2 h).
5. Verify NEXT_PUBLIC_SITE_URL=www on prod; submit sitemap to Bing, add IndexNow; add key-facts block to llms.txt (1 h).

## Files cited
apps/web/app/robots.ts, apps/web/app/llms.txt/route.ts, apps/web/lib/site.ts:7
