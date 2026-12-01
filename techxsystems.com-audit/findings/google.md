# Google API findings (tier 2 credentials, run 2026-11-14)

## Result: no usable Google history obtained. Baseline NOT available.

| Source | Status |
|---|---|
| CrUX / CrUX History: techxsystems.com, www.techxsystems.com, vercel.app | No data (insufficient Chrome traffic for eligibility). No field CWV; use PSI lab data. |
| GSC | Service account sees only `sc-domain:pixelcaption.com`. techxsystems.com NOT added: query and URL inspection return no access. |
| GA4 | Configured default property 552718171 returns permission denied. It is not confirmed to be techxsystems. |
| Indexing API | Not used (read-only). |

## Owner actions
1. GSC: Search Console > Settings > Users and permissions > Add user: claude-service-agency@webogon-automation.iam.gserviceaccount.com, Restricted/Full. Use the domain property (DNS-verified) if one exists.
2. GA4: Admin > Property Access Management > add the same email as Viewer, on the techxsystems property. Send the property ID.
3. Until then, a 301 list cannot come from GSC. Use the old sitemap, IIS logs, GA4 landing pages, or a crawl of the old site instead.
