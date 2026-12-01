# Schema.org / JSON-LD audit: techxsystems.com (staging: techxsystem-website-web.vercel.app)

Date: 2026-11-14. Method: curl of 17 URLs (all HTTP 200), JSON-LD parsed, compared with `apps/web/lib/schema.tsx` (holds JsonLd, siteSchema, serviceSchema), `apps/web/app/layout.tsx:46`, `apps/web/app/services/[slug]/page.tsx:57`, `apps/web/app/blog/[slug]/page.tsx:48`, `apps/web/lib/site.ts:7`.

## Score: 72 / 100

## Detected
| Page | Blocks | Types |
|---|---|---|
| All 17 pages (layout) | 1 | `@graph`: Organization `/#organization`, WebSite `/#website` |
| 6 service pages | +1 | `@graph`: Service `/services/{slug}#service`, BreadcrumbList |
| /blog/how-we-use-analytics | +1 | BlogPosting (no @id) |
| Others (/, /services, /work, /how-it-works, /pricing, /about, /contact, /free-trial, /blog, /faq, /techx-vs-ai-editors) | 0 extra | Org + WebSite only |

No Microdata or RDFa. No FAQPage, HowTo, aggregateRating or Review anywhere. All JSON-LD parses, uses `https://schema.org`, and is server-rendered.

## What works
- Every @id and url targets `https://www.techxsystems.com` (default in `lib/site.ts:7`, overridable by `NEXT_PUBLIC_SITE_URL`). Canonicals match. The staging host leaks nowhere.
- The @id graph is consistent. Service.provider, WebSite.publisher and BlogPosting.publisher all point to `/#organization`, which resolves.
- Starting prices are modelled correctly: Offer with `UnitPriceSpecification.minPrice` plus `unitText` (image, room, floor, video). This matches the "from" rule.
- No fabricated ratings or reviews. FAQPage is deliberately omitted (comment in `schema.tsx:5`).
- `<` is escaped in the JSON output, so script injection is not possible.
- Dates are ISO 8601. Breadcrumb URLs are absolute.

## Findings

### Medium
1. **BlogPosting is thin, and the author is typed wrong.**
   - Evidence: `author: {"@type":"Person","name":"TechX Systems"}`. There is no `image`, no `dateModified`, no `@id`, and `mainEntityOfPage` is a bare string.
   - Fix: make the author an Organization (reference `/#organization`). Add `image` (required for Article rich results), `dateModified`, `@id` and a WebPage `mainEntityOfPage`. Fix in `app/blog/[slug]/page.tsx:48`.
2. **No BreadcrumbList outside service pages.** /pricing, /about, /contact, /how-it-works, /work, /faq, /free-trial, /blog, /blog/{slug} and /techx-vs-ai-editors have none. Add a shared `breadcrumbSchema()` helper in `schema.tsx`.
3. **No page-type nodes.** The site has no AboutPage, ContactPage, CollectionPage or Blog entities, and no Offer catalog on /pricing. The ready-to-paste JSON-LD below covers these.
4. **Organization has no `sameAs`.** Add the real LinkedIn and other profile URLs (a placeholder is marked below). Do not invent any.

### Low
5. **Offer lacks `availability`.** Optional, but it makes the Offer complete. It also lacks `price`. This is intentional for a starting price, but note that Google Product and Merchant rich results will not apply to a Service anyway.
6. **Org `contactPoint` is noisy.** There are 7 entries, two of them for the head office, and the names read "London office, London". Collapse to one per office or region. Use E.164 phone numbers, for example `+917417620537` or `+91-741-762-0537`, instead of free-form spacing. Fix in `schema.tsx:35-38`.
7. **Logo is `/icon.svg`.** Google prefers a raster logo of at least 112x112 px (PNG or WebP) for Organization. Use a PNG and add `ImageObject` with width and height.
8. **Org type is generic.** Organization is acceptable for an India-based remote studio. `ProfessionalService` would be more specific, but do not use LocalBusiness with a customer-facing address. The London entry (118 Pall Mall) may be a virtual office, so confirm before treating it as a location.
9. **Org `description` repeats marketing copy** ("Ten photos free") that can change. Keep it factual.
10. **WebSite has no SearchAction.** This is correct, since the site has no search. Leave it out.

### Info
11. FAQPage: none present. Do not add one (no Google SERP benefit since May 2026). If /faq is genuine user Q&A, QAPage is the type, but this is a published FAQ, so skip schema for it.
12. The Service nodes' `serviceType` duplicates `name`. Use a category instead, for example "Real estate photo editing".

## Recommended code changes (no repo edits were made)
- `schema.tsx`: add `breadcrumbSchema(trail)`, `articleSchema()`, `pageSchema(type, ...)`, `pricingSchema()`.
- Wire them into the pages that have no page-level `JsonLd` call.

## Ready-to-paste JSON-LD

### /pricing: WebPage + OfferCatalog (starting prices)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebPage",
      "@id": "https://www.techxsystems.com/pricing#webpage",
      "url": "https://www.techxsystems.com/pricing",
      "name": "Pricing",
      "isPartOf": { "@id": "https://www.techxsystems.com/#website" },
      "about": { "@id": "https://www.techxsystems.com/#organization" },
      "breadcrumb": { "@id": "https://www.techxsystems.com/pricing#breadcrumb" }
    },
    {
      "@type": "BreadcrumbList",
      "@id": "https://www.techxsystems.com/pricing#breadcrumb",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.techxsystems.com/" },
        { "@type": "ListItem", "position": 2, "name": "Pricing", "item": "https://www.techxsystems.com/pricing" }
      ]
    },
    {
      "@type": "OfferCatalog",
      "@id": "https://www.techxsystems.com/pricing#catalog",
      "name": "TechX Systems starting prices",
      "itemListElement": [
        { "@type": "Offer", "itemOffered": { "@id": "https://www.techxsystems.com/services/photo-editing#service" }, "priceCurrency": "USD", "priceSpecification": { "@type": "UnitPriceSpecification", "minPrice": 0.5, "priceCurrency": "USD", "unitText": "image" } },
        { "@type": "Offer", "itemOffered": { "@id": "https://www.techxsystems.com/services/virtual-twilight#service" }, "priceCurrency": "USD", "priceSpecification": { "@type": "UnitPriceSpecification", "minPrice": 1, "priceCurrency": "USD", "unitText": "image" } },
        { "@type": "Offer", "itemOffered": { "@id": "https://www.techxsystems.com/services/virtual-staging#service" }, "priceCurrency": "USD", "priceSpecification": { "@type": "UnitPriceSpecification", "minPrice": 8, "priceCurrency": "USD", "unitText": "room" } },
        { "@type": "Offer", "itemOffered": { "@id": "https://www.techxsystems.com/services/drone-editing#service" }, "priceCurrency": "USD", "priceSpecification": { "@type": "UnitPriceSpecification", "minPrice": 0.5, "priceCurrency": "USD", "unitText": "image" } },
        { "@type": "Offer", "itemOffered": { "@id": "https://www.techxsystems.com/services/floor-plans#service" }, "priceCurrency": "USD", "priceSpecification": { "@type": "UnitPriceSpecification", "minPrice": 5, "priceCurrency": "USD", "unitText": "floor plan" } },
        { "@type": "Offer", "itemOffered": { "@id": "https://www.techxsystems.com/services/video-editing#service" }, "priceCurrency": "USD", "priceSpecification": { "@type": "UnitPriceSpecification", "minPrice": 25, "priceCurrency": "USD", "unitText": "video" } }
      ]
    }
  ]
}
```
Note: the virtual staging price carries `// confirm price` in `lib/site.ts:58`. Confirm $8/room before publishing. Prices must come from `lib/content`, not be hard-coded.

### /about: AboutPage; /contact: ContactPage (same pattern)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "AboutPage",
      "@id": "https://www.techxsystems.com/about#webpage",
      "url": "https://www.techxsystems.com/about",
      "name": "About TechX Systems",
      "isPartOf": { "@id": "https://www.techxsystems.com/#website" },
      "about": { "@id": "https://www.techxsystems.com/#organization" },
      "breadcrumb": { "@id": "https://www.techxsystems.com/about#breadcrumb" }
    },
    {
      "@type": "BreadcrumbList",
      "@id": "https://www.techxsystems.com/about#breadcrumb",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.techxsystems.com/" },
        { "@type": "ListItem", "position": 2, "name": "About", "item": "https://www.techxsystems.com/about" }
      ]
    }
  ]
}
```
For /contact, change `@type` to `ContactPage` and the name, URL and breadcrumb to /contact.

### Blog post: corrected BlogPosting (replaces current block)
```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "@id": "https://www.techxsystems.com/blog/how-we-use-analytics#article",
  "headline": "How we use analytics on our website",
  "description": "We use Google Analytics and Search Console to see how photographers find and use our site. Here's what we see, and why it's for marketing only.",
  "datePublished": "2026-11-04",
  "dateModified": "2026-11-04",
  "image": ["https://www.techxsystems.com/blog/how-we-use-analytics/opengraph-image"],
  "author": { "@id": "https://www.techxsystems.com/#organization" },
  "publisher": { "@id": "https://www.techxsystems.com/#organization" },
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://www.techxsystems.com/blog/how-we-use-analytics" },
  "isPartOf": { "@type": "Blog", "@id": "https://www.techxsystems.com/blog#blog", "url": "https://www.techxsystems.com/blog", "name": "TechX Systems blog" },
  "keywords": "Privacy, Our website"
}
```
Verify the image URL exists, or use a real hero image of at least 1200 px wide.

### Organization additions (merge into `siteSchema`)
```json
{
  "@type": "Organization",
  "@id": "https://www.techxsystems.com/#organization",
  "logo": { "@type": "ImageObject", "url": "https://www.techxsystems.com/logo-512.png", "width": 512, "height": 512 },
  "sameAs": ["REPLACE_WITH_REAL_LINKEDIN_URL"]
}
```
`sameAs` is a placeholder. Fill in real profile URLs or omit the property. Never publish the placeholder.
