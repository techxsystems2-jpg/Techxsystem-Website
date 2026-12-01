# Performance audit: techxsystem-website-web.vercel.app (2026-11-14)

Method: PSI v5 (Lighthouse 13.x, simulated throttling, one run per cell) via pagespeed_check.py. Single runs: expect +/-5 pts noise.
Field data (CrUX): none for any URL (vercel.app host / insufficient traffic). INP therefore cannot be measured; lab TBT is the proxy. Re-check CrUX on www.techxsystems.com after launch.

**Performance score: 92/100** (avg of 10 runs ~98; mobile Home is the one miss).

## Metrics (Perf / A11y / BP / SEO | FCP, LCP, TBT, CLS, Speed Index)
| Page | Dev | Perf | A11y | BP | SEO | FCP | LCP | TBT | CLS | SI |
|---|---|---|---|---|---|---|---|---|---|---|
| / | M | **90** | 100 | 100 | 100 | 1.0s | **2.9s** | 30ms | 0.019 | **5.7s** |
| / | D | 97 | 100 | 100 | 100 | 0.4s | 0.6s | 30ms | 0.001 | 1.8s |
| /services/photo-editing | M | 96 | 100 | 100 | 100 | 0.9s | 2.7s | 70ms | 0 | 2.5s |
| /services/photo-editing | D | 99 | 100 | 100 | 100 | 0.3s | 0.5s | 40ms | 0 | 1.3s |
| /work | M | 100 | 100 | 100 | 100 | 0.9s | 0.9s | 40ms | 0 | 2.3s |
| /work | D | 99 | **96** | 100 | 100 | 0.3s | 0.9s | 60ms | 0 | 0.9s |
| /pricing | M | 99 | **97** | 100 | 100 | 1.0s | 1.0s | 30ms | 0 | 3.7s |
| /pricing | D | 100 | **97** | 100 | 100 | 0.3s | 0.3s | 70ms | 0.001 | 0.9s |
| /free-trial | M | 100 | 100 | 100 | 100 | 0.9s | 0.9s | 30ms | 0 | 1.9s |
| /free-trial | D | 100 | 100 | 100 | 100 | 0.3s | 0.3s | 20ms | 0 | 1.1s |

CWV (lab): LCP good everywhere except Home mobile 2.9s and Service mobile 2.7s (needs improvement, >2.5s). CLS good everywhere (Home mobile 0.019, not 0). INP: no field data; TBT 20-70ms suggests low risk.
Targets: mobile 95+ missed on Home (90); CLS 0 missed on Home (0.019/0.001); a11y 100 missed on /work desktop (96) and /pricing (97).

## Findings
1. **HIGH - Home mobile LCP 2.9s, Speed Index 5.7s, perf 90.** LCP-breakdown, render-blocking (est. 500ms) and image-delivery (36 KiB) insights fail; 15 layout shifts logged (CLS 0.019). Evidence: PSI home mobile. Source: features/home/HeroCollage.tsx (hero collage tiles load after `ready`, client-gated; LCP photo depends on JS hydration). Fix: render the LCP photo in server HTML with fetchPriority="high" and a correct `sizes`; keep blurred tiles low priority/after idle; reserve tile boxes to remove shifts. SI 5.7s vs LCP 2.9s indicates late-painting collage; paint it in SSR.
2. **MEDIUM - Render-blocking CSS on every page (500-580ms mobile, 50-120ms desktop).** Single ~123 KB stylesheet (comment in next.config.ts). inlineCss was tried and rejected (doubles HTML). Alternatives: split non-critical CSS, reduce Tailwind output / unused classes, confirm CSS is served with immutable caching and over HTTP/2 (already). Expect -300ms FCP/LCP on mobile.
3. **MEDIUM - Service page mobile LCP 2.7s; unused JS 300ms est.** features/service-art/ServiceVisual.tsx / ServiceArt.tsx already use eager+high priority; remaining cost is CSS blocking plus JS (97 KiB unused desktop). Lazy-load below-fold client components (motion/react, @number-flow/react) with next/dynamic.
4. **MEDIUM - Unused JS 77-100 KiB on /work, /pricing, /free-trial, /services.** Shared chunk(s) loaded on all pages. Check the layout-level client providers (useSite/useServices) and motion imports; use `LazyMotion` + `domAnimation` or CSS for simple effects.
5. **LOW - Legacy JavaScript 14 KiB on every page.** Polyfills for modern browsers; set a modern `browserslist` in apps/web/package.json (or accept Next defaults and check third-party chunks).
6. **LOW - Server response (TTFB) 100-340ms flagged on Home/Pricing mobile.** Pages are static (cacheComponents); first-hit cold edge likely. Verify x-vercel-cache: HIT and avoid dynamic APIs in layout.
7. **LOW - Image delivery: /work desktop 242 KiB savings, lcp-discovery-insight failing; /services desktop 19 KiB.** Source: features/work/Gallery.tsx; first gallery image should be fetchPriority="high" and not lazy, with sizes matched to the grid; qualities limited to 50/75 (next.config.ts) so use 50 for large grid tiles where acceptable.
8. **LOW - Forced reflow** on Home, Work desktop, Pricing desktop: layout reads (getBoundingClientRect/offsetWidth) in client effects; batch reads or use ResizeObserver.
9. **A11y (best-practices/SEO 100 all)** - color-contrast failures on /work desktop (96) and /pricing (97): low-contrast text-ink-3 (e.g. features/work/Gallery.tsx:99 "View" label; app/pricing/page.tsx:96 arrow icon link, text-ink-3 on hover bg). Use text-ink-2 (AGENTS.md rule 6 bans ink-3 for body text). Exact failing nodes not captured by the wrapper script; confirm with a full PSI/Lighthouse report.
10. **INFO** - No third-party scripts surfaced as an opportunity; total weight 684 KiB on Home mobile (fine). No render-blocking fonts flagged. Mobile Lighthouse 95+ is met on 4 of 5 pages.

## Priority
1) Home hero LCP/SSR (finding 1) -> gets Home to 95+. 2) CSS render blocking (2). 3) Contrast fixes (9) -> a11y 100. 4) JS trim (3, 4, 5).
