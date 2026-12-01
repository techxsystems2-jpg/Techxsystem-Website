# Cluster findings: "real estate photo editing" (TechX Systems)

Date: 2026-11-14. Scope: analysis only, no repo edits.

## Method and limits (read first)
- 5 live SERP lookups run: "real estate photo editing service", "outsource real estate photo editing", "real estate photo editing pricing per image", "virtual twilight real estate photos", "HDR real estate photo editing tips".
- The search tool returns ~17-20 links per query (not a clean top-10), so overlap scores below are **estimates at URL + domain level**, not a full pairwise matrix. The other ~30 keywords are grouped by intent and SERP-type judgement, flagged "unverified". Re-run with a rank tracker (Ahrefs/Semrush/SerpAPI) before committing to the grouping.
- No search volumes were available. Pillar choice rests on breadth, not volume.
- Vendor claims seen in SERPs (prices, "76% more views", turnaround) are marketing and must NOT be reused as stats in TechX content. The only price TechX may state is "from $0.50 an image" (AGENTS.md section 1).

## SERP landscape (observed)
- Dominant domains across all 5 queries: photoup.net (many /learn/ articles), imagen-ai.com, phixer.net, styldod.com, retouchinglabs.com, photographyforrealestate.net, homejab.com, virtuance.com, boxbrownie.com.
- Result types: vendor service pages + vendor "best of" lists + how-to blogs. A new site competes mainly through specific, experience-based, photographer-facing pages, not generic guides.

## Overlap estimates (observed pairs)
| Pair | Shared URLs (observed) | Shared domains | Verdict |
|---|---|---|---|
| "editing service" vs "outsource editing" | 0 | photoup, imagen-ai, photographyforrealestate | Interlink (2-3 equivalent, domain-level); separate posts, same cluster |
| "editing service" vs "pricing per image" | 1 (photoup /best-real-estate-photography-photo-editing) | photoup, photographyforrealestate | Interlink |
| "outsource editing" vs "pricing per image" | 0 | photoup | Interlink |
| "virtual twilight" vs "editing service" | 0 | phixer (service-adjacent) | Separate; link only |
| "HDR editing tips" vs "editing service" | 0 | photoup, imagen-ai, styldod, retouchinglabs | Separate (informational how-to vs commercial) |
| "HDR editing tips" vs "virtual twilight" | 0 | phixer | Separate |

Reading: the head commercial terms are served by different URLs on the same few domains, so each needs its own page. Informational how-to terms do not overlap with the commercial ones.

## Intent groups (keywords; navigational removed)
Commercial (head): real estate photo editing service; real estate photo editing services; best real estate photo editing services; outsource real estate photo editing; real estate photo editing company; real estate photo editing for photographers; real estate photo editing India/offshore; real estate photo editing pricing per image; how much does real estate photo editing cost; real estate photo editing turnaround; real estate photo editing vs AI editing (unverified grouping).
Commercial (service-specific): virtual twilight service; virtual staging service; drone photo editing; floor plan redraw service; real estate video editing service; HDR / flambient blending service.
Informational: HDR real estate photo editing tips; how to edit real estate photos; virtual twilight how it works; is virtual twilight misleading / disclosure; virtual staging disclosure rules; how to brief a photo editor; DIY vs outsource editing; Lightroom workflow for real estate; photo editing workflow for real estate photographers; real estate photo editing checklist.
Transactional: real estate photo editing free trial; order/upload photos for editing.
Navigational (excluded): photoup, boxbrownie, imagen login, etc.

## Clusters and mapping to existing pages
Pillar: /services/photo-editing (broadest, "real estate photo editing service"). Service pages are hubs for their own cluster.

| Cluster | Hub (existing) | Existing supporting pages | Gap |
|---|---|---|---|
| A. Core editing and outsourcing | /services/photo-editing | /pricing, /how-it-works, /faq, /techx-vs-ai-editors | No outsourcing guide, no cost explainer, no turnaround/brief content |
| B. Virtual twilight and staging | /services/virtual-twilight, /services/virtual-staging | /shoot-guides | No how-it-works or disclosure content |
| C. Drone, floor plan, video | /services/drone-editing, /floor-plans, /video-editing | none | No supporting content at all |
| D. Workflow and technique (informational) | /services/photo-editing | /shoot-guides, /blog/how-we-use-analytics (off-topic) | HDR/flambient, workflow, briefing |

Risk: /pricing, /how-it-works, /techx-vs-ai-editors and /services/photo-editing may compete for "real estate photo editing pricing/service". Keep /pricing as the owner of "pricing" terms; the new cost article must target the explainer intent ("how much does it cost", ranges by method) and link to /pricing, not duplicate it. Cannibalization check: confirm with Search Console once indexed (unverified).

## Proposed articles (12), commercial first
No stats or customer claims; only facts from docs/old-site-content.md and "from $0.50 an image". Every claim needs a source or TechX's own process. Copy goes through marketing-skills:copywriting.

| # | Priority | Intent | Working title / target keyword | Cluster | Links up to hub |
|---|---|---|---|---|---|
| 1 | P1 | Commercial | How to outsource real estate photo editing: what to hand off and how to brief | A | /services/photo-editing |
| 2 | P1 | Commercial | Real estate photo editing cost: how pricing models work (per image, per shoot, credits) | A | /pricing, /services/photo-editing |
| 3 | P1 | Commercial | How to choose a real estate photo editing service: a checklist | A | /services/photo-editing, /how-it-works |
| 4 | P1 | Commercial | Offshore vs onshore real estate photo editing for photographers in the US, AU and UK | A | /services/photo-editing, /faq |
| 5 | P1 | Commercial | Virtual twilight service: what a good edit needs from your source photo | B | /services/virtual-twilight |
| 6 | P2 | Commercial | Virtual staging: when to use it, and what to look for in a provider | B | /services/virtual-staging |
| 7 | P2 | Commercial | Human editors vs AI editing for real estate: where each fits | A | /techx-vs-ai-editors (support, do not duplicate) |
| 8 | P2 | Informational | HDR vs flambient blending: workflow differences for editors | D | /services/photo-editing |
| 9 | P2 | Informational | Virtual twilight and virtual staging disclosure: what to tell agents and buyers (check MLS and local rules, cite sources) | B | /services/virtual-twilight, /services/virtual-staging |
| 10 | P3 | Informational | Real estate photo editing workflow: shoot, upload, edit, deliver | D | /how-it-works, /shoot-guides |
| 11 | P3 | Commercial | Drone photo editing for listings: what to capture so edits go smoothly | C | /services/drone-editing |
| 12 | P3 | Commercial | Floor plan redraws from sketches: what to send | C | /services/floor-plans |
| 13 (opt) | P3 | Commercial | Real estate video editing: preparing footage for an outsourced edit | C | /services/video-editing |

Overlap rule for writers: #1, #3, #4 are close in intent; keep each to one angle (what to hand off / how to evaluate / location tradeoffs) and verify SERP overlap before drafting. If overlap with #1 is 7+, merge.

## Internal link matrix
Mandatory: every article links to its hub (above) and hub links back to it (add a "Related guides" block on each service page). Pillar /services/photo-editing links to all of Cluster A and D articles.

Recommended (within cluster):
- A: 1 <-> 2, 1 <-> 3, 1 <-> 4, 2 -> /pricing, 3 -> /how-it-works, 7 <-> /techx-vs-ai-editors, 3 <-> 7
- B: 5 <-> 6, 5 <-> 9, 6 <-> 9
- C: 11 <-> 12, 11 <-> 13, 12 <-> 13
- D: 8 <-> 10, 10 -> /shoot-guides, 8 -> /services/photo-editing

Optional cross-cluster: 1 -> 5; 4 -> 2; 10 -> 1; 8 -> 5; 9 -> 3; 11 -> 8; any article -> /faq where the question appears there.

Existing orphan risk: /blog/how-we-use-analytics is off-topic. Link it from the blog index only; do not count it toward cluster link minimums.

Minimum incoming links per article (target 3): hub, one cluster peer, blog index. Clusters C articles have only 2 peers until #13 ships; add an optional link from the pillar to reach 3.

## Not done / next
- Full 30-50 keyword SERP pair matrix (needs a rank API; WebSearch is not a top-10 feed).
- Volume and difficulty data.
- Schema (Article, BreadcrumbList) and word counts to be set at drafting (pillar 2500-4000, spokes 1200-1800 per skill spec).
