# TechX Systems: SEO audit (pre-migration)

- **Audited:** https://techxsystem-website-web.vercel.app (staging), treated as **https://www.techxsystems.com**
- **Date:** 2026-11-14
- **Business type:** B2B service (offshore real estate photo editing, India, serving US, AU and UK photographers). Not a local business.
- **Detail:** per-area files in `findings/`, screenshots in `screenshots/`

## SEO Health Score: 76 / 100

| Category | Weight | Score |
|---|---|---|
| Technical SEO | 22% | 78 |
| Content quality | 23% | 72 |
| On-page SEO | 20% | 79 |
| Schema | 10% | 72 |
| Performance (CWV, lab) | 10% | 92 |
| AI search readiness | 10% | 66 |
| Images | 5% | 70 (estimated from the content, SXO and performance checks) |

The score covers how the new site is built. It does **not** cover the migration. Five problems in "Before cutover" below would cost rankings on launch day whatever the score says.

## Before cutover (migration blockers)

1. **There are no 301 redirects from the old site.** The old IIS site has 16 `.aspx` pages, and all of them return 404 on the new build. `next.config.ts` has no `redirects()`. The full old-to-new map is in `findings/sitemap.md` (also in `ACTION-PLAN.md`). Old blog-post URLs were not listed, so check `blog.aspx` by hand.
2. **The production domain doesn't serve HTTPS today.** Canonicals, the sitemap, `robots.txt`, OG tags and JSON-LD all point to `https://www.techxsystems.com`. That host currently gives no response over HTTPS, and only the old site answers over HTTP. At cutover:
   - point both the apex and www at Vercel;
   - make www the primary domain;
   - 301 the apex and all `http://` requests to `https://www`;
   - confirm certificates for both hosts.
3. **The staging site can be indexed.** `*.vercel.app` sends no `X-Robots-Tag` and its robots.txt says `Allow: /`. Add `X-Robots-Tag: noindex` when `VERCEL_ENV !== "production"`. After launch, 301 the vercel.app host to www.
4. **`NEXT_PUBLIC_SITE_URL` (`lib/site.ts:7`)** must be `https://www.techxsystems.com` in Vercel Production. Every canonical, sitemap and llms.txt URL comes from it.
5. **There is no Google baseline yet.** The plugin's service account can't read a Search Console or GA4 property for techxsystems.com. If none exists, verify a Search Console domain property now, while the old site is live, so before/after can be compared. Then add `claude-service-agency@webogon-automation.iam.gserviceaccount.com` as a user. After cutover, submit the sitemap to Search Console and to Bing.

## Top issues on the new site

| # | Severity | Issue | Where |
|---|---|---|---|
| 1 | High | `/services/virtual-staging` shows unfinished copy ("The full staging menu is being confirmed with the studio."), and its "From $8 / room" price is marked "confirm price" | `lib/site.ts:58`, staging page (verified) |
| 2 | High | Proof claims shown but not yet confirmed: "500+ clients", "4.9 rating" (open item `docs/OPEN_ITEMS.md`), and a competitor price of "$0.22–0.50" (`docs/competitors.md:56`) | home, `/techx-vs-ai-editors` |
| 3 | Medium | Bulk plan says "24/7 support", but the stated hours are 9 AM–7 PM IST | `/pricing` (verified) |
| 4 | Medium | Unknown blog slugs return **200** "Post not found" (soft 404) | `app/blog/[slug]/page.tsx` (verified) |
| 5 | Medium | Service pages are thin (about 255–560 words) and share one template; photo-editing and drone repeat the same pricing block word for word | `features/services/` |
| 6 | Medium | Mismatched search intent: no page fits "outsource real estate photo editing" or "HDR real estate photo editing" (those searches return guides and tutorials); the blog has 1 post, and it's a privacy notice | `findings/sxo.md`, `findings/cluster.md` |
| 7 | Medium | Mobile tap targets under 44px (header CTA 32px, sticky bar 36px), and many 14px paragraphs; three fixed bars take about 25% of a mobile screen | `findings/visual.md` |
| 8 | Medium | Home mobile: Performance 90, LCP 2.9s, CLS 0.019. Hero images wait for a client-side `ready` flag | `features/home/HeroCollage.tsx` |
| 9 | Medium | Organization has no `sameAs`, so AI search engines can't tie the brand to other profiles; brand mentions elsewhere on the web are unverified | `lib/schema.tsx` |
| 10 | Low | Only the blog post has `lastmod` in the sitemap; BlogPosting `author` is a Person named "TechX Systems"; Organization lists 7 contact points; logo is SVG; images have empty or generic alt text | `findings/schema.md`, `findings/sitemap.md` |

## What already works
- Pages are prerendered HTML, so content is crawlable without JavaScript. Each page has one H1 and its own title and meta description. Canonicals are set and point to www.
- Every price is phrased "from", with no violations found.
- Security headers are in place: HSTS, CSP, nosniff, Referrer-Policy and Permissions-Policy.
- Unknown URLs (outside the blog) return a real 404 with noindex.
- `/client-login` and `/shoot-guides` are correctly marked noindex.
- The sitemap is built from the admin CMS: 21 URLs, all returning 200. The image sitemap lists 87 work photos, all returning 200.
- llms.txt is complete, and AI crawlers are allowed.
- Desktop Lighthouse scores 97–100. Best-practices and SEO score 100 on every page.
- Service pages have Service, Offer (`minPrice`) and BreadcrumbList structured data.

## Corrections made while combining the specialist reports
- **FAQPage schema.** The technical and GEO checks both suggested adding FAQPage to `/faq`. Google retired FAQ rich results on 2026-05-07, so this report doesn't recommend it for search results. Only longer, standalone FAQ answers are recommended, for AI search citations.
- **Client count.** The content check reported "120+ clients". The live homepage actually says **"500+"** (checked).

## Gaps in this audit
- **Google data:** none. There was no Search Console, GA4 or CrUX access, and the vercel.app host has too little traffic for CrUX.
- **Backlinks:** none. The domain isn't in Common Crawl, there are no Moz or Bing API keys, and the TLS handshake to the old site hung. Use the Search Console "Links" report as the redirect-priority list.
- **Keyword data:** grouping is based on 5 web searches, with no search-volume data.
- **Local SEO and maps checks:** skipped, because this isn't a local business and DataForSEO isn't connected.
- **Ecommerce check:** skipped, because the site doesn't sell products online.
- **Drift baseline:** captured for the staging homepage. Run `/seo drift compare` after cutover.
