# USDA half — scrape decision log

*(Latest entries at the bottom.)*

## Outcome: APHIS scrape SUCCEEDED (no NASS fallback needed)

**Timestamp:** 13 December 2026, 01:23–01:42 UTC (≈19 minutes of the 45-minute budget used).

## What was attempted, in order

1. Direct HTTP GET of the APHIS livestock page and known data file paths — **HTTP 403** from this
   sandbox (the block that motivated the 45-minute rule in the build plan).
2. Datalumos mirror (the November-researched fallback host) — also **HTTP 403** (Cloudflare).
3. Full headless browser (real Chrome, real TLS): the APHIS page loads, but the data lives inside an
   embedded **Tableau dashboard** iframe (`publicdashboards.dl.usda.gov`, workbook
   `VS_Cattle_HPAIConfirmedDetections2024`).
4. Direct Tableau CSV-export API calls from fetch — **HTTP 410/400** (session-bound; parameters are
   injected by the dashboard's own JS, not constructable from outside).
5. Drove the dashboard like a human: clicked *Download Data → Download Crosstab → CSV → Download*,
   captured the resulting tempfile URL via an XHR interceptor, fetched the CSV payload.

## What the scrape yielded

`data/aphis_dairy_cases.json` — **1,239 confirmed dairy-cattle premises**, each row:
confirmation date, state, APHIS Special ID, production type (1,237 Dairy Milking Cows, 2 Backyard
Producer). Cross-checks against external references:

- **22 distinct states** — exactly matches the AVMA dairy-H5N1 state list (verified Nov 2026).
- **2024: 919 rows, 2025: 171, 2026: 149** — consistent with CIDRAP's "detections dropped sharply
  over the warm-weather months" and the 2026 resurgence (Jun 49, Oct 48, Nov 11).
- Most recent row: **03-Dec-26, Oklahoma (OK 004)** — the outbreak is still live this week.
- The 1,239 premises here vs the "1,790 total affected herds" cited in press coverage: the
  dashboard's list counts unique dairy-cattle premises with published Special IDs; the 1,790 figure
  counts affected herds including re-infections and non-listed premises. Both numbers are cited with
  their definitions where used.

## Decision

No fallback invoked. The NASS county cattle-density layer (the documented fallback) was not needed;
the APHIS join stays on real confirmations, not modeled density. The one honest caveat, stated on
the site's methods section: the dashboard publishes **state-level rows, not county-level** premises
locations, so the APHIS half of the county join remains a state flag.

---

# Map milestone — Leaflet vs deck.gl

**Timestamp:** 13 December 2026, ~06:25–07:10 UTC.

The build plan said: *Leaflet choropleth with toggle layers and date slider — deck.gl via CDN only
if Leaflet cannot take the county-week aggregate.*

**Decision: Leaflet 1.9.4 alone; deck.gl not loaded.**

Why: the county-week aggregate is small — 400 counties × 13 weeks ≈ 3,350 rows, a ~34 KB embedded
JSON blob. Leaflet's `preferCanvas`-style vector rendering handles 400 GeoJSON county polygons
(one layer object per county) at interaction speed with no perceptible lag; measured rendering
during testing: 343 painted counties, slider re-style per week in the low milliseconds. The
geometry comes from the us-atlas `counties-10m.json` CDN file (US Census, public domain), which
includes states + nation in one download, so the dairy-state overlay needed no second source.
deck.gl (~600 KB+ of CDN weight, WebGL context, more API surface) buys nothing at this data scale
and would only add a heavier page. The fallback stays documented for one scenario: if the map ever
moves to *site-level* point data at feed scale (133k rows since 2021) or adds animated
time-layer transitions deck.gl is genuinely better at, that is the moment to switch — not at 400
county polygons.

Layer architecture (panes, bottom→top): dark CARTO tiles → dairy-state amber wash (fill .13) →
coverage layer (sky outline, sampled counties only) → county choropleth (share of sampled weeks
with ≥1 detection, five-step scale) → dashed amber dairy-state boundaries (tooltippable). All
three overlays toggle independently; the slider moves a trailing 4/8/13-week window across all
layers at once, and the ▶ button plays the 13-week window end-to-end.

Verified before shipping: 30/30 data cross-checks (window sums vs the county-week JSON, Dallas 12
detections, Washington OR 17/44, APHIS per-state cumulative counts at week 13), headless-browser
interaction tests (slider, span cycle, all three toggles, play/pause, panel collapse, tooltips),
and pixel-palette checks of screenshots at 1280×800 and 375×700 (no horizontal overflow, no
legend/slider overlap — on ≤640px the standalone legend is hidden and the color scale moves into
the control panel).

---

# Map default view (owner's pick) + zoom affordance fix

**Timestamp:** 13 December 2026, ~14:00 UTC.

The build book assigned the default first-time view to the project owner. Their pick, now shipped
as `map.html` defaults:

1. **Camera:** whole continental US, zoom 4 (unchanged).
2. **Zoom buttons:** the original Leaflet default `+`/`−` control sat top-left, *fully hidden
   under the control panel* — so the map gave no sign of being zoomable. Fixed: control moved to
   **top-right** and enlarged (34px buttons, amber hover) so the affordance is unmistakable.
   Scroll-wheel and pinch zoom were already on.
3. **Slider:** starts at the week of **2026-11-30** — the last complete week (the Dec 7 week is
   partial, data through Dec 8; the HUD marks it when selected).
4. **Window:** the full **13-week** trailing window (the span toggle still cycles 4 → 8 → 13).
   All three layers on at load. The ▶ button now always restarts from September so the animation
   tells the whole story.

# Weekly chart rebased to deduplicated numbers

**Found during the map default-view work:** the homepage hero, county table, and map all use the
county-week aggregate (10,474 samples / 209 detections, deduplicated by county-day), but the
weekly SVG chart was built from **raw feed-row counts** (11,993 samples / 213 detections — e.g.
wk of Nov 23 showed 34 raw vs 29 deduplicated). Same page, two definitions of "detection" — the
hero's 209 did not match the chart's sum.

**Fix:** `h5watch_weekly.json` regenerated from the county-week aggregate, so every number on the
site now shares the county-day-deduplicated semantics (chart sums to exactly 209 detections /
10,474 samples; Oregon weekly share still shown in amber). Bar heights, tooltips, aria-label and
caption regenerated through `h5watch_build.py`. The raw feed-row count (11,993) remains what it
always was — the pre-dedup row count in the ingest summary — not a "detections" number.
