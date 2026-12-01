# Backlink Profile: techxsystems.com (2026-11-14)

Tier 0 only (no Moz/Bing/DataForSEO keys). Score: **INSUFFICIENT DATA** (fewer than 4 scoring factors have data; no numeric score is given on purpose).

## Data collected
| Source | Result | Confidence |
|---|---|---|
| Common Crawl (cc-main-2026-jan-feb-mar), techxsystems.com | Not in crawl or rankings. PageRank, harmonic centrality: null | 0.50 |
| Common Crawl, techxsystem-website-web.vercel.app | Not in crawl or rankings | 0.50 |
| Verify crawler | Not run: no known-backlink list supplied | n/a |
| Live fetch of techxsystems.com | TLS handshake hung from the audit host (IP 188.42.97.51 resolved); sitemap/robots/HTML not read | n/a |
| Vercel host | HTTP 200 | direct |

Common Crawl absence means "too small or not sampled" in the quarterly graph. It is NOT proof of zero links.

## Findings
| # | Severity | Finding | Recommendation |
|---|---|---|---|
| 1 | High | Referring domains, linked target URLs, anchor text and toxicity could not be measured. No free source gives them. | Export from Google Search Console (Links > Top linked pages, Top linking sites, Top linking text) and Bing Webmaster Tools for techxsystems.com. Or add a Moz key (free, 2,500 rows/month). Re-run this audit afterwards. |
| 2 | High | Link equity is unknown, so redirect priority cannot be ranked by links. | Until GSC data exists, 301 every URL on the old site (sitemap plus GSC "Pages" report) to its closest new equivalent. Never redirect to the homepage by default. |
| 3 | Medium | techxsystems.com did not answer TLS from the audit host. | Re-check from another network. Confirm the old site is still serving, since a crawl failure would also hide links. |
| 4 | Low | Nothing links to the vercel.app host in Common Crawl (not crawled). | Expected for a staging host. Add `noindex` or a canonical to techxsystems.com until cutover. After cutover, 301 the vercel.app host to the production domain. |
| 5 | Info | No toxic or spam pattern was detected, but none could be checked (no spam score source). | Review the GSC linking-sites list for spam domains after export. |

## Linked URLs needing redirects
Not determinable from Tier 0 data. Fill in from the GSC export:
| Old URL | Links (GSC) | New URL |
|---|---|---|
| (pending GSC export) | | |

Minimum set: homepage, all service pages, pricing, contact, blog posts and any PDFs or images with external links. The URL list is in `docs/old-site-content.md` and `docs/sitemap.md`.

## Not scored
All 7 factors lack data: referring domains, quality distribution, anchors, toxicity, velocity, follow ratio, geography.
