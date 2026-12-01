# Content Quality and On-Page SEO audit: TechX Systems (staging)

Audited: https://techxsystem-website-web.vercel.app, 22 URLs, all HTTP 200, fetched 2026-11-14 with curl. Production domain will be https://www.techxsystems.com.
Word counts are approximate main-content text, with nav and footer chrome removed. The Home and Pricing counts are inflated by roughly 100 words of inline NumberFlow CSS.

## Scores

| Area | Score |
|---|---|
| Content Quality | **72 / 100** |
| On-Page SEO | **79 / 100** |
| E-E-A-T (internal model) | 66: Experience 60, Expertise 62, Authoritativeness 55, Trustworthiness 76 |
| AI citation readiness | 62 |

## What works

- The voice is specific and concrete ("10-16 h", "7 PM to 8 AM New York", Check 1 / Check 2 QC). It avoids generic AI filler.
- Every price in body text, titles and metas is phrased "from". Exact rates appear only inside the calculator and the sample-order widget. The pricing page says "Prices are starting rates".
- Titles are 21-63 characters, so none truncate. Titles and meta descriptions are unique, and each page has a correct self-canonical. Each page has exactly one H1.
- Service pages carry BreadcrumbList, Service and Offer JSON-LD. Home has Organization and WebSite. The blog post has BlogPosting with a datePublished.
- Transparency is good. Phone, email and WhatsApp are listed, and there are offices in Aligarh, Delhi and London. Refunds, terms and privacy pages exist. Staged images are disclosed as staged. The "when an AI app is enough" section is honest.
- robots.txt and the sitemap are sound (21 URLs), and /shoot-guides is correctly `noindex, follow`.

## Findings

### HIGH

**H1. Unverified trust claims in the home hero.**
- Evidence: the home page shows "Serving 120+ clients, 4.9 rating". `docs/OPEN_ITEMS.md:57` records the owner's figures as "500+ clients" and "4.9", and says both must be confirmed before launch. The site says 120+, which contradicts the repo's own record. The site gives no source for the 4.9, and there is no review-platform link or Review markup.
- Rule: unproven numbers break the "no invented claims" rule.
- Fix: confirm the client count and link the rating to a verifiable profile (Google, Trustpilot or similar), or remove both.

**H2. Competitor price "$0.22-0.50" on /techx-vs-ai-editors and the home Compare table.**
- Evidence: `docs/competitors.md:56` says the $0.22 price "was only seen on a test version of their site, so check it before quoting".
- Risk: an unsourced competitor price is a legal and trust risk.
- Fix: verify and cite it with a date, or reword to "AI apps usually cost less per photo".

**H3. Visible placeholders on /services/virtual-staging.**
- Evidence: the page reads "The full staging menu is being confirmed with the studio" and "Staging price and styles: to confirm with TechX". The headline price "From $8 / room" is unconfirmed too. The page is thin at about 275 words.
- Fix: resolve before launch, or noindex the page and drop it from the sitemap until it is confirmed.

**H4. Staging is indexable.**
- Evidence: the staging host serves canonicals to www.techxsystems.com, robots.txt allows `/`, and there is no meta robots tag.
- Fix: make sure the staging host is noindex or password-protected. The canonicals themselves are right for launch.

### MEDIUM

**M1. "24/7 support" contradicts the stated hours.**
- Evidence: the Bulk plan card (home, pricing, photo-editing) says "24/7 support". The footer says "9 AM - 7 PM IST", and /contact says "Weekdays 9 AM - 7 PM IST".
- Fix: state what is true, such as "WhatsApp replies outside hours".

**M2. Thin and duplicated service pages.**
- Estimated main-content words: photo-editing 560, drone 540, twilight 335, floor-plans 295, staging 275, video 255. All are below the 800-word service-page floor, which is a coverage guide and not a ranking factor. Four are under 350.
- All six share one template: hero, six to eight feature cards, FAQ, CTA. Photo-editing and drone repeat the same three-level pricing block verbatim (Essential/Signature/Luxury plus Bulk). That block is the largest near-duplicate on the site.
- Each page lacks unique experience content: sample before/after detail, failure modes, file specs and regional rules.
- Fix: add 300-500 words of unique content per service, such as what gets rejected, example turnarounds, MLS and staging-disclosure notes. Show drone, floor-plan and video rates in their own units, not the photo-level block.

**M3. Weak author and expertise signals.**
- Evidence: the About page names no people, and the founder is unnamed. "DLF, Jaypee and Ansals" is unsourced. The blog post's author is a Person called "TechX Systems", which is not a real person. No credentials appear.
- Fix: add a named founder and team lead with bio, photo and LinkedIn. Use a real author on posts, and add `sameAs` to the Organization markup.

**M4. Testimonials look real but cannot be verified.**
- Evidence: the Fayth Rebiero quote matches `docs/old-site-content.md:51`, so it is traceable to the old site. It shows only "Client · USA", with no business name or link. The other names (Jerry Suhrstedt, Stan Patrick, Maven, Shane Bailey) show without visible quotes in the extracted text.
- Fix: add a business name, a link to the original source, and permission dates. Do not add any quote you cannot trace.

**M5. The blog is nearly empty, and its one post is not a blog post.**
- Evidence: /blog has about 115 words. "How we use analytics" is a one-minute privacy notice (about 350 words), dated 4 Nov 2026 with no dateModified. The blog meta promises tips on "brackets, twilights, windows, skies", which nothing delivers. /shoot-guides says "Coming soon" and is noindex, yet it is still linked from the footer.
- Fix: publish 3-5 real expert posts (bracket shooting, real vs virtual twilight, MLS rules, overnight workflow), or rewrite the meta to match. Move the analytics note to /privacy. Unlink /shoot-guides until it is ready.

**M6. Internal-linking gaps.**
- The main nav has only Services, Work, How it works, Pricing and Contact. /faq, /techx-vs-ai-editors and /blog are reachable only from the footer.
- Service pages do not link to each other in body copy (twilight to photo editing, staging to twilight). Their only cross-links are the shared list.
- /how-it-works and /pricing do not link to /refunds or /terms. The footer "Reviews" link points to /about#reviews, an anchor, not a page.
- Fix: add contextual links from service FAQs to /faq and /pricing, add "related services" links, and link /techx-vs-ai-editors from /pricing and the home page.

**M7. AI-citation readiness is middling.**
- Strong: FAQ answers are short and quotable, and the headline facts ("from $0.50 an image", "10-16 h", "10 photos free") are consistent.
- Gaps: key facts sit in widgets and cards, not prose. There is no "TechX at a glance" statement (founded 2016, India studio, serves US/AU/UK, rates, QC steps). There is no FAQPage markup and no "last updated" dates. The same five FAQ questions repeat on /, /services and /faq, and three repeat on /free-trial and /contact.
- Fix: add an at-a-glance block on /about, put FAQPage markup on /faq only, add "Last updated" to pricing, FAQ and policy pages, and keep the full FAQ set on /faq.

### LOW

- **L1. Trial scope in metas.** Floor-plans and video titles show "$5 / floor" and "$25 / video", yet their metas end "Try 10 photos free". The trial covers photos, so clarify it.
- **L2. Repeated H2s.** The footer H2s ("Services, Company, Resources, Start") appear on every page, and the CTA H2 repeats on about 10 pages. On the six service pages and the blog post, the footer H2s come before the H1 in source order (Suspense streaming). Content is in the raw HTML, so crawlability is fine, but consider `<p>` or `<h3>` for the footer headings.
- **L3. H1 line breaks.** Two-sentence H1s are joined without a space in the extracted text ("listing.We do"). Add a space around the break.
- **L4. Short metas.** /privacy (98), /faq (106) and /free-trial (106) are short but acceptable.
- **L5. Alt text.** /work uses generic alt text ("Interior edit by TechX" repeated across images). Describe each image.
- **L6. Utility titles.** "Terms", "Privacy" and "Refunds" are unique but plain. Add a keyword, for example "Terms: starting prices and billing".
- **L7. Contact detail.** Add a full postal address and legal entity name for the offices.
- **L8. MLS answer.** "Are your edits MLS-compliant?" is answered in one line. Name the rules covered and add a regional disclaimer.
- **L9. Freshness.** Only the blog post has a date. Add dateModified to the pricing and policy pages.
- **L10. Timeline entry.** "2026 Virtual staging returns" on About implies a gap and reads oddly. Clarify or remove it.

## Duplicate and template analysis

- Service pages are one template, as described in M2. Only the feature cards and two FAQ answers differ.
- FAQ questions repeat across pages, as described in M7.
- Boilerplate (nav, footer, CTA band, contact strip) is about 110 words per page, which is normal.
- No duplicate titles or metas were found.

## Readability

Sentences are short and active, with few adjectives. The estimated Flesch Reading Ease is about 70-80 (grade 5-7), which suits busy photographers. "Brackets" is the only jargon, and the audience knows it. The policy pages are readable, but brief for legal text. These are estimates, not a computed score.

## Per-page table

H1 shows the rendered text with the line break as a space. Lengths are in characters.

| Page | Title | T len | M len | H1 | Words |
|---|---|---|---|---|---|
| / | TechX Systems · Real estate photo editing, overnight | 52 | 150 | You shoot the listing. We do the rest. | ~1250 |
| /services | Real estate photo editing services · TechX Systems | 50 | 136 | One team for every edit. Send the whole shoot. | ~390 |
| /services/photo-editing | Photo editing & HDR: from $0.50 / image · TechX Systems | 55 | 141 | Bright, straight, true to life. Photo editing by hand. | ~560 |
| /services/virtual-twilight | Virtual twilight: from $1.00 / image · TechX Systems | 52 | 127 | Dusk, without the dusk shoot. Daytime exteriors turned to twilight. | ~335 |
| /services/virtual-staging | Virtual staging: from $8 / room · TechX Systems | 47 | 115 | Empty rooms, furnished. In the style buyers expect. | ~275 |
| /services/drone-editing | Drone & aerial: from $0.50 / image · TechX Systems | 50 | 144 | Aerials that match the ground set. Sky, colour and lot lines. | ~540 |
| /services/floor-plans | Floor plans: from $5 / floor · TechX Systems | 44 | 130 | Your sketch, redrawn. Clean 2D and 3D floor plans. | ~295 |
| /services/video-editing | Video editing: from $25 / video · TechX Systems | 47 | 129 | Clips in, property tour out. Two- to three-minute listing videos. | ~255 |
| /work | Work: real estate photo edits · TechX Systems | 45 | 134 | The work. Real shoots, edited by our studio. | ~175 |
| /how-it-works | How it works: listing-ready by morning · TechX Systems | 54 | 155 | From shoot to listing, while you sleep. | ~570 |
| /pricing | Pricing: from $0.50 an image · TechX Systems | 44 | 143 | Pay for what we deliver. No contract, no minimum. | ~700 |
| /about | About the studio · TechX Systems | 32 | 137 | Started by two people. Now a studio of editors in India. | ~320 |
| /contact | Contact · TechX Systems | 23 | 152 | Talk to a person. An editor, not a ticket queue. | ~515 |
| /free-trial | Free trial: 10 photos edited free · TechX Systems | 49 | 106 | Send ten photos. Judge the result. | ~320 |
| /blog | Blog: real estate photo editing tips · TechX Systems | 52 | 142 | The TechX blog. Shooting and editing, from the studio. | ~115 |
| /blog/how-we-use-analytics | How TechX uses Google Analytics: marketing only · TechX Systems | 63 | 138 | How we use analytics on our website | ~350 |
| /faq | Questions · TechX Systems | 25 | 106 | Questions, answered. Before you send your first shoot. | ~260 |
| /techx-vs-ai-editors | TechX vs AI photo editors · TechX Systems | 41 | 128 | TechX vs AI editors. Fast is good. Checked is better. | ~240 |
| /privacy | Privacy · TechX Systems | 23 | 98 | Privacy. What we collect, and why. | ~370 |
| /terms | Terms · TechX Systems | 21 | 112 | Terms. How ordering works. | ~255 |
| /refunds | Refunds · TechX Systems | 23 | 116 | Refunds. You pay for what we deliver. | ~180 |
| /shoot-guides (noindex) | Shoot guides · TechX Systems | 28 | 148 | Shoot guides. Coming soon. | ~80 |

The /shoot-guides meta is a generic homepage-style line that does not describe the page. It is moot while the page is noindex.

## Priority order

1. H1: confirm or remove the 120+ / 4.9 hero claims.
2. H2: verify or reword the $0.22 competitor price.
3. H3 and H4: resolve the staging placeholders and block the staging host.
4. M1: fix the "24/7 support" contradiction.
5. M2: deepen the service pages and de-duplicate the pricing block.
6. M3 and M4: add named people and verifiable reviews.
7. M5 to M7: fill the blog, add internal links and citation blocks.

## Not checked

- No Lighthouse or Core Web Vitals run, and no JS-rendered DOM comparison. Text came from raw HTML, including the hidden streamed Suspense blocks.
- Image quality (before/after) was not judged visually.
- Source files were read only for the cited docs.
