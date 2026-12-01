# SXO findings: techxsystem-website-web.vercel.app (staging of www.techxsystems.com)

Date: 2026-11-14. Label: **SXO Gap Score** (separate from SEO Health Score).

## SXO Gap Score: 58 / 100

| Dimension | Score | Evidence |
|---|---|---|
| Page type | 10/15 | Service pages match the dominant SERP type for 4 of 7 keywords. No page for HDR, outsourcing or pricing-comparison intent. |
| Content depth | 7/15 | Service pages are 277-491 words. SERP rivals run long, with comparison tables, sample galleries and FAQs. Blog has 1 post. |
| UX signals | 11/15 | Clear CTA ("Try 10 photos free"), price in the title and meta. Hero H1s are brand-voice, not keyword-led. Virtual staging shows an unfinished-copy placeholder. |
| Schema | 9/15 | Service + Offer + UnitPriceSpecification + BreadcrumbList on 4 service pages. Home has Organization only. No FAQPage, Review, VideoObject or ImageObject. `/pricing`, `/faq` and `/free-trial` have no page-specific schema. |
| Media | 9/15 | 2-5 images per service page, no video. Many images have empty alt text. `/work` has 28 images but no alt text. |
| Authority | 7/15 | Testimonials exist. No named logos, review count, "since 2016" proof block or third-party reviews on the service pages. |
| Freshness | 5/10 | One blog post. No dated content or updates. |

## SERP consensus (WebSearch, top results per keyword)

| Keyword | Dominant page type | Confidence | Notable signals |
|---|---|---|---|
| real estate photo editing | Vendor service/landing pages, mixed with "best of" listicles (PhotoUp, Imagen) | ~60% service, ~30% listicle | Prices $0.70-$12 per image, turnaround and free-trial claims. |
| real estate photo editing services | Same, but listicle share is higher ("11 best...", PropertyUpdate, Styldod) | ~50% service, ~40% listicle | Competitors are PhotoUp, BoxBrownie, Phixer, FixThePhoto, EPE-REAL, Color Clipping. |
| virtual staging services | Vendor service pages plus listicles (Bob Vila, Inman) and marketplace listings (Fiverr) | ~55% service, ~30% listicle, ~15% marketplace | $25-$150 per room is quoted. Before/after galleries are expected. |
| virtual twilight | Mixed, leaning informational: blog explainers ("why they work") plus vendor pages (Virtuance, HomeJab, Fotober) | ~50% informational/blog, ~40% service | Questions about legality and whether it is worth it. $30-80 per photo is quoted. |
| outsource real estate photo editing | Informational guides and blog posts ("why outsource", "myths"), mostly PhotoUp and Phixer | ~85% blog or guide | Service pages barely appear. |
| hdr real estate photo editing | Tutorials and how-to posts, plus AI tool pages (Imagen) | ~70% tutorial or tool | Outsourced HDR from $1.00 per image is the only service-page signal. |
| real estate floor plan services | Vendor service pages, with a few listicles and Fiverr marketplace gigs | ~60% service, ~25% marketplace | Prices $23-$140+. Bundled with photography. |

Limitation: WebSearch gives ranked results but not SERP features (PAA, AI Overview, snippets), so these were not assessed.

## Keyword to page map

| Keyword | Matching page | Fit |
|---|---|---|
| real estate photo editing | `/` and `/services/photo-editing` | OK. Two pages compete for the term. The home H1 has no keyword. |
| real estate photo editing services | `/services` (title: "Real estate photo editing services") | Matches exactly, but the H1 "One team for every edit" has no keyword. |
| virtual staging services | `/services/virtual-staging` | Page type matches. Content is thin and holds a placeholder. |
| virtual twilight | `/services/virtual-twilight` | MEDIUM mismatch: the SERP wants explainer content as well as a service page. |
| outsource real estate photo editing | None (nearest: `/how-it-works`, `/techx-vs-ai-editors`) | HIGH mismatch. No guide page. |
| hdr real estate photo editing | `/services/photo-editing` ("Photo editing & HDR") | HIGH mismatch. The SERP is tutorials and tools. There is no dedicated HDR page or guide. |
| real estate floor plan services | `/services/floor-plans` | Page type matches. 294 words and "from $5" pricing are weak against rivals. |

## Page-type mismatches

1. **CRITICAL/HIGH: "outsource real estate photo editing".** SERP = guides and blog posts. The site has no equivalent. The best candidate (`/how-it-works`) has no keyword in its title or H1, and the blog has 1 post.
2. **HIGH: "hdr real estate photo editing".** SERP = tutorials and tools. The site has only a generic photo-editing page, with "HDR" as a title suffix.
3. **MEDIUM: "virtual twilight".** Half the SERP is informational (why it works, legality, cost vs a real shoot). The site page is 327 words and carries no FAQ.
4. **MEDIUM: listicle keywords ("real estate photo editing services").** About 30-40% of the SERP is "best of" lists. A service page cannot take those slots. Counter with a comparison page and third-party review proof.
5. ALIGNED: virtual staging, floor plans (page type only).

## User stories (each tied to a SERP signal)

1. As a US photographer with a backlog, I want to know the per-image price and turnaround before I upload. Signal: every top result quotes price and 24-hour turnaround.
2. As a photographer comparing vendors, I want to see whether the studio is human-edited or AI. Signal: Imagen and AI tools sit in the top results next to human studios.
3. As an agent or photographer wondering about virtual twilight, I want to know if it is allowed and whether it is worth it. Signal: the SERP is full of "why they work" and legality content.
4. As a photographer unsure about outsourcing, I want to know what I lose, what I save and how to hand over my style. Signal: the SERP is guides such as "myths" and "benefits".
5. As a buyer ready to decide, I want a free trial with no contract. Signal: PhotoUp and others offer free trial edits. TechX already has this.

Stages covered: awareness (2, 3, 4), consideration (1, 2), decision (5).

## Persona scoring (Relevance / Clarity / Trust / Action, 25 each)

| Persona | Rel | Clr | Trust | Act | Total | Weakest area and fix |
|---|---|---|---|---|---|---|
| US real estate photographer | 21 | 19 | 14 | 21 | 75 | Trust: add named client logos and a review count. Show turnaround on every service page. |
| Brokerage marketing manager | 15 | 15 | 11 | 14 | 55 | No team, volume or contract page. Add a bulk pricing and onboarding section, plus an invoicing and SLA statement. |
| AU/UK photographer | 15 | 16 | 10 | 17 | 58 | Prices are in USD only. No AU/UK spelling, time-zone turnaround or AU/UK MLS examples. Add a regional section on `/how-it-works` and `/pricing`. |
| Virtual staging buyer | 14 | 12 | 10 | 16 | 52 | "The full staging menu is being confirmed" reads as unfinished. Add styles, examples and a staging price-per-room FAQ. |
| Skeptical photographer (AI vs human) | 20 | 18 | 14 | 18 | 70 | The `/techx-vs-ai-editors` page is a strength. Add proof with side-by-side before/after samples. |

Recommendations are ordered weakest persona first: brokerage manager, AU/UK, virtual staging buyer.

## Findings

| # | Severity | Finding | Recommendation |
|---|---|---|---|
| 1 | HIGH | No guide or content page for "outsource real estate photo editing". The SERP is about 85% guides. | Add a guide such as "Outsourcing real estate photo editing: cost, turnaround, what to hand over". Link it to the free trial. |
| 2 | HIGH | No HDR-specific page or tutorial. | Add an "HDR and flambient editing" page, or expand `/services/photo-editing` with a workflow explainer, a sample gallery and an HDR-specific H2. |
| 3 | HIGH | `/services/virtual-staging` carries unfinished copy ("The full staging menu is being confirmed") and has only 2 images and 277 words. | Finish the copy, add before/after examples, a room-style list and a price FAQ. The unconfirmed copy conflicts with the "real proof only" rule. |
| 4 | MEDIUM | Hero H1s use brand voice ("One team for every edit.") and carry no target keyword. Titles are fine. | Keep the voice. Add a keyword-bearing subhead or H2 directly under each H1. |
| 5 | MEDIUM | Service pages are thin (277-491 words). Rivals have long guides, comparison tables and galleries. | Grow each page to 800-1,200 words with a pricing table, a turnaround table and an FAQ block. |
| 6 | MEDIUM | Schema gaps: no FAQPage (the site has a `/faq` and per-page FAQs), no Review/AggregateRating, no VideoObject, no page-specific schema on `/pricing`, `/faq` or `/free-trial`. | Run `/seo schema`. Add FAQPage and Review only where the content is real. |
| 7 | MEDIUM | Empty alt text on many images (2 on each service page, 27 on `/how-it-works`, 28 on `/work`). | Describe each image, for example "Before and after virtual twilight, ranch exterior". |
| 8 | MEDIUM | Blog has 1 post, so informational intent (twilight, outsourcing, HDR) has no coverage. | Publish 4-6 posts mapped to the keywords. Start with outsourcing and virtual twilight (legality and cost). |
| 9 | MEDIUM | Two pages target the head term "real estate photo editing" (`/` and `/services/photo-editing`). Cannibalization risk. | Make the home page brand and navigation focused. Point the head term at `/services/photo-editing` or `/services`. |
| 10 | LOW | No AU/UK-specific signals (GBP/AUD pricing, regional spelling). | Add a regional note and prices in local currency, or a "we edit for AU/UK" section. |
| 11 | LOW | No video media. Competitors show demos. | Add a short before/after reel on the home page and the twilight page. |
| 12 | INFO | Virtual twilight is priced "from $1.00 / image", but the site-wide headline is "from $0.50". | Keep the "from $0.50" claim tied to photo editing. Check that twilight, staging ($8 / room) and floor-plan ($5 / floor) pricing is verified with the owner. |

## Limitations

- SERPs came from WebSearch results only: no real ranking positions, SERP features, volume or CTR data, and results can vary by location. Staging domains are not indexed, so there are no live rankings for the site.
- The staging canonical and sitemap point to `www.techxsystems.com`. Production behaviour was not checked.
- Pages were fetched with plain curl, not `render_page.py`, so JS-rendered content was not inspected. Word counts include nav and footer text.
- Competitor page depth was not measured page by page.
- Persona scores are analyst estimates from page content, not user testing.
- Cross-skill: `/seo schema` for the schema work, `/seo content` for E-E-A-T, `/seo page` for the thin pages.

Generate a PDF report? Use `/seo google report`.
