# Sitemap audit: techxsystem-website-web.vercel.app/sitemap.xml (2026-11-14)

**Score: 82/100**

Method: fetched the sitemap, requested each `<loc>` path on the staging host, sampled every image URL, crawled the homepage's internal links, read `app/sitemap.ts` and `app/robots.ts`, and crawled the old IIS site over HTTP.

## Summary
- Valid XML. 21 URLs, 87 unique image entries (all on /work). Far below the 50k URL / 50MB limits.
- All 21 `<loc>` paths return 200 on staging, with no redirects.
- All 87 image URLs return 200 as image/webp.
- robots.txt references the sitemap and disallows /admin, /api/, /lab.
- Sitemap is dynamic: services, work gallery, blog posts and per-page noindex flags come from the admin CMS via getContent.

## Findings

| # | Severity | Finding | Evidence | Recommendation |
|---|---|---|---|---|
| 1 | High (launch blocker) | Sitemap and robots.txt point to https://www.techxsystems.com, which does not serve this site. HTTPS does not respond (curl exit 60) and HTTP serves the old IIS site, where /sitemap.xml and /robots.txt return 404. | `curl http://techxsystems.com/sitemap.xml` returns 404. | At cutover, point DNS to Vercel, confirm HTTPS works, and verify /sitemap.xml on www before submitting it to Search Console. Redirect the apex to www. |
| 2 | Medium | `lastmod` appears on 1 of 21 URLs (the blog post, 2026-11-04). The 20 static pages have none. | `grep -c lastmod` returns 1. | Add real `lastModified` values: the service and work pages from CMS `updatedAt`, static pages from the last meaningful edit. Do not use `new Date()` on every build, which makes all dates identical. |
| 3 | Medium | Blog slug route returns HTTP 200 for unknown posts. /blog/nope returns a "Post not found" page with noindex but status 200, a soft 404. | `curl` shows title "Post not found", status 200. | Call `notFound()` so the status is 404. |
| 4 | Low | /shoot-guides and /client-login are linked from the homepage but not listed. Both have `noindex, follow`. | Homepage hrefs. Meta robots checked on both. | Leave them unlisted. This is consistent: noindex pages stay out of the sitemap. If shoot-guides is meant to rank, remove the noindex and add it to `routes` (it is a content page). Keep client-login noindexed. |
| 5 | Low | /lab and /admin return 200 on staging. Both are noindex and disallowed in robots.txt, and neither is in the sitemap. | `curl` | Fine. Note that a robots disallow combined with noindex means crawlers cannot see the noindex tag. This is harmless here because nothing links to them. |
| 6 | Low | Query URLs `/work?cat=int|ext|aer|twi|yacht` are linked from the homepage but not listed. | Homepage hrefs. | Correct to leave out. Make sure the canonical on these URLs is /work. |
| 7 | Info | Image sitemap lists all 87 Work gallery photos, all 200 (webp). No title or caption fields. | Sample was the full set. | Optional. Alt text on the page matters more, because Google no longer uses image:title or image:caption. |
| 8 | Info | No `priority` or `changefreq`, which is correct. Legal pages (/privacy, /terms, /refunds) are listed, which is acceptable. | | None. |
| 9 | Info | A new post or a new service added in the admin appears automatically. A page set to noindex in Search & sharing is dropped from the sitemap. Gaps: /faq, /techx-vs-ai-editors, legal pages and per-service SEO cannot be hidden, because they are not in the `hidden` map. A hidden /blog also hides all posts. | `sitemap.ts` | Optional: add those routes to the `hidden` map if the admin should control them. |

## Missing indexable pages
None. Every internal link from the homepage that is indexable is listed.

## Old site (http://techxsystems.com, IIS, .aspx)
There is no sitemap.xml and no robots.txt (both 404). The URLs below come from the nav and homepage links, and all return 200 today. Without 301s these 16 URLs will 404 and lose their rankings.

| Old URL | New URL (301) | Note |
|---|---|---|
| /index.aspx | / | |
| /about-us.aspx | /about | |
| /contact-us.aspx | /contact | |
| /pricing.aspx | /pricing | |
| /blog.aspx | /blog | |
| /interior.aspx | /services/photo-editing | Or /work?cat=int. Pick one. |
| /exterior.aspx | /services/photo-editing | |
| /real-estate-photo-enhancement.aspx | /services/photo-editing | Closest match |
| /twillight-and-day-to-dusk.aspx | /services/virtual-twilight | |
| /virtual-twilight.aspx | /services/virtual-twilight | |
| /drone.aspx | /services/drone-editing | |
| /floor-plan.aspx | /services/floor-plans | |
| /floor-plan-conversion-in-2d-and-3d.aspx | /services/floor-plans | |
| /video-editing.aspx | /services/video-editing | |
| /yacht.aspx | /work?cat=yacht | Or /services/photo-editing. No yacht service page exists. |
| /web-designing.aspx | /services | Old off-topic service. No equivalent, so 301 to /services or let it 410. |

Also redirect case and trailing variants (`.aspx` in any case) and old blog post URLs. Blog posts on blog.aspx could not be enumerated, so check the blog page manually for per-post links. Old assets under /assets/* can 404.
Implement the redirects in `next.config` `redirects()` as permanent entries, and keep them live for at least 12 months.

## Not verified
- www.techxsystems.com HTTPS behaviour after cutover.
- Per-page canonical tags.
- Old-site deep blog post URLs.
