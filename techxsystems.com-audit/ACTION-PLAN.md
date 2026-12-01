# Action plan: techxsystems.com migration and SEO

Each item lists what it depends on (**dep**), how to tell it failed (**fail if**), and a signal to watch (**watch**).

## Phase 0: before cutover (blockers)

1. **Turn off indexing of staging.** Add `X-Robots-Tag: noindex, nofollow` to `next.config.ts` `headers()` when `VERCEL_ENV !== "production"`.
   - Fail if: `curl -I https://techxsystem-website-web.vercel.app` shows no noindex header.
   - Watch: `site:techxsystem-website-web.vercel.app` returns 0 results.
2. **Add 301 redirects in `next.config.ts` `redirects()`** (`permanent: true`). Keep them for at least 12 months.

   | Old | New |
   |---|---|
   | /index.aspx | / |
   | /about-us.aspx | /about |
   | /contact-us.aspx | /contact |
   | /pricing.aspx | /pricing |
   | /blog.aspx | /blog |
   | /interior.aspx, /exterior.aspx, /real-estate-photo-enhancement.aspx | /services/photo-editing |
   | /twillight-and-day-to-dusk.aspx, /virtual-twilight.aspx | /services/virtual-twilight |
   | /drone.aspx | /services/drone-editing |
   | /floor-plan.aspx, /floor-plan-conversion-in-2d-and-3d.aspx | /services/floor-plans |
   | /video-editing.aspx | /services/video-editing |
   | /yacht.aspx | /work?cat=yacht |
   | /web-designing.aspx | /services (or 410) |

   Match `.aspx` case-insensitively. Before cutover, list the old blog-post URLs from `blog.aspx` by hand and add them.
   - Fail if: any old URL returns 404 or goes through more than one redirect after launch.
   - Watch: Search Console → Pages → "Not found (404)" stays flat.
3. **Set Vercel Production `NEXT_PUBLIC_SITE_URL=https://www.techxsystems.com`.**
   - Fail if: the production canonical or sitemap `<loc>` isn't www.
4. **Set up a Search Console domain property for techxsystems.com and add the service account** (`claude-service-agency@webogon-automation.iam.gserviceaccount.com`). Do the same in GA4 as Viewer.
   - Export Performance → Pages (top pages by clicks) and Links → Top linked pages. Every URL in those exports must appear in the redirect table.
   - Then re-run `/seo google` to capture a baseline.
5. **Fix content that must not go live.**
   - Remove the virtual-staging placeholder copy and confirm the $8/room price (`lib/site.ts:58`).
   - Confirm or remove "500+ clients" and "4.9 rating".
   - Confirm the competitor "$0.22–0.50" price or drop it.
   - Change "24/7 support" to match the 9 AM–7 PM IST hours.

## Phase 1: cutover day

6. **DNS:** point the apex and www to Vercel and make www primary. The apex redirects to www, and `http` redirects to `https`. Confirm certificates on both hosts.
   - Fail if: `curl -I http://techxsystems.com/pricing.aspx` takes more than 2 hops to reach `https://www.techxsystems.com/pricing`.
7. **Search engines:** submit `https://www.techxsystems.com/sitemap.xml` in Search Console and Bing Webmaster Tools, and request indexing of the home page and the 6 service pages.
8. **Drift check:** run `/seo drift compare` against the baseline captured today.

## Phase 2: weeks 1–3 (high-impact fixes)

9. **Soft 404 on the blog:** call `notFound()` for unknown slugs in `app/blog/[slug]/page.tsx`. Fail if an unknown slug returns 200.
10. **Mobile usability:**
    - Make the header CTA, sticky bar, menu button and chips at least 44px.
    - Make body text 16px.
    - Reduce the stacked fixed bars on mobile.
    - Give the home page a real primary button in the hero on mobile.
11. **Home LCP:** server-render the first hero photo with `priority`/`fetchPriority="high"` and reserve the tile boxes (`features/home/HeroCollage.tsx`).
    - Watch: PSI mobile score of 95+ and CLS of 0.
12. **Schema:**
    - Add `sameAs` with real profile URLs (create LinkedIn, YouTube and Google Business profiles first).
    - Add BreadcrumbList on non-service pages.
    - Fix BlogPosting (author should be the Organization; add `image`, `dateModified` and `@id`).
    - Add OfferCatalog on `/pricing`. Ready-to-paste JSON-LD is in `findings/schema.md`.
    - Don't add FAQPage for search results; Google retired them.
13. **Sitemap:** give static pages real `lastModified` dates (not the build time).

## Phase 3: month 2 (content and authority)

14. **Service pages:** expand each to about 700–1,000 words of service-specific content, covering what's included, turnaround, before/after examples, and a short answer-style FAQ. Remove the duplicated pricing block. All copy goes through `marketing-skills:copywriting`, using facts from `docs/old-site-content.md` only.
15. **New pages for mismatched searches:** write an "Outsourcing real estate photo editing" guide and an HDR/flambient explainer (`findings/sxo.md`).
16. **Blog:** publish the 12 articles from `findings/cluster.md`, commercial topics first, each linking to its service page.
17. **AI search:** rewrite slogan H2s as question headings, write 100–160-word standalone FAQ answers, and add named people on About (E-E-A-T).
18. **AU and UK signals:** mention those markets, add time-zone or turnaround copy for them, and add `areaServed` to the schema.

## Phase 4: ongoing

- Check Search Console Pages, 404s and Links every week for 8 weeks after cutover.
- Check CrUX on the www origin once there's enough traffic (about 4 weeks after launch).
- Add a free Moz API key, then re-run `/seo backlinks`.
- Re-run `/seo audit` 30 days after launch.
