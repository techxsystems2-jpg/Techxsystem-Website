# Visual / mobile audit: techxsystem-website-web.vercel.app

Viewports: desktop 1440x900, mobile 390x844 (DPR 2, touch). Screenshots: `../screenshots/{home,services-photo-editing,pricing,free-trial,contact}-{desktop,mobile}.png`.
Note: `claude-seo run` only allows bundled scripts (capture_screenshot.py rejects output dirs outside cwd/home and is fixed at 1920), so a custom Playwright script was used for 1440/390 captures and DOM metrics.

**Visual score: 78 / 100**

## Passes
- No horizontal scroll at 390px on any page (scrollWidth 390).
- H1 visible above the fold on all 5 pages, both viewports (bottom edge at most 388px).
- "From $0.50" visible above the fold on mobile on / (hero sub-line) and /pricing (badge + Essential card).
- Layout shift negligible: CLS 0 to 0.0023 on desktop, 0.0198 on mobile / (well under 0.1).
- Body paragraph text mostly 16px+; hero and pricing intro text is large and readable.

## Findings

| # | Severity | Finding | Evidence | Recommendation |
|---|---|---|---|---|
| 1 | Medium | Header and announcement-bar CTAs are small: header "Start free trial" is 110x32 (below 44px). Nav links are 48px tall but only 31-76px wide (Work 31x48, Pricing 40x48). Mobile "Open menu" is 40x40; sticky bottom "Start trial" is 88x36. | home-mobile.png, pricing-mobile.png | Raise header CTA, menu button and sticky bar button to min-height/width 44px. |
| 2 | Medium | Many inline text links are 19-21px tall (See all prices, Try 10 photos free, Follow an order, Call/WhatsApp/email on /contact, footer phone/email 19px, footer service links 33px, hero chips Exterior/Interior/Twilight/Aerial 34px). About 30-43 elements per page fall under 44px. | home-mobile.png, contact-mobile.png | Add vertical padding (py-3) or `min-h-11` to text links and chips, especially footer and contact rows. |
| 3 | Medium | Small text under 16px: 14px in ~20-30 paragraphs/list items per page (pricing, service pages), plus 10-13px labels (e.g. contact page 10/12/12.5px). Mono uppercase labels such as "ESSENTIAL INCLUDES:" are small. | pricing-mobile.png, contact-mobile.png | Raise body copy to 16px; keep sub-14px only for non-essential decorative labels. |
| 4 | Medium | Three stacked fixed layers on mobile: announcement strip + 88px fixed header (about 160px with the strip), plus a 52px fixed bottom bar ("10 photos free, no card / Start trial") on every page except /free-trial. About 25% of the 844px viewport is chrome. The same CTA appears three times above the fold (strip, header button, bottom bar). | home-mobile.png, pricing-mobile.png | Drop the top announcement strip on mobile (the bottom bar already carries it), or merge strip and header. Keep one persistent CTA. |
| 5 | Medium | Home mobile has no primary hero button. The only visible blue CTA above the fold is the header "Start free trial"; the hero action is a Dropbox-link/upload box, which asks for more effort than a button. Intent is clear but the CTA is small (32px). | home-mobile.png | Add a full-width "Start free trial" button under the sub-line, or enlarge the header button to 44px. |
| 6 | Low | Desktop: "From $0.50" is not above the fold on / (1440x900) or service pages (only in the hero sub-line on mobile). It is first seen below the fold on desktop. | home-desktop.png, services-photo-editing-desktop.png | Add a price chip near the hero CTA (as /pricing does). |
| 7 | Low | /pricing H1 second line ("No contract, no minimum.") is light grey, with low contrast against the pale background. | pricing-mobile.png | Darken to meet 4.5:1 contrast (large text needs 3:1; check actual ratio). |
| 8 | Low | Hidden 1x1 inputs on /free-trial (file input, "volume" controls) are present and fine, but the pricing form inputs are 32px high (595x32 desktop, 306x32 mobile). | pricing-mobile.png | Set pricing-calculator inputs to at least 44px tall. |
| 9 | Low | Mobile / CLS 0.0198 (hero comparison slider and chips loading in). Not a failure, but the highest measured. | home-mobile.png | Reserve aspect-ratio on the slider image. |
| 10 | Info | /free-trial desktop has a sticky summary panel ("10 free / Editing your ten...") at top 566 of an 802px viewport; it does not overlap content in screenshots. The "Skip to content" link is correctly off-screen. | free-trial-desktop.png | None. |

## Above the fold summary
| Page | H1 | Value prop | Primary CTA (mobile) | "From $0.50" (mobile) |
|---|---|---|---|---|
| / | yes | yes | header button 32px + upload box | yes |
| /services/photo-editing | yes | yes | "Try 10 photos free" 189x44 | no (below fold) |
| /pricing | yes | yes | "Start free trial" 286x44 | yes |
| /free-trial | yes | yes | form (name, studio, email) | n/a |
| /contact | yes | yes | "Chat on WhatsApp" 197x44, "Send a message" 156x44 | n/a |
