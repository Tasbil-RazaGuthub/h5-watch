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

---

# County cattle data: Esri Living Atlas (2022 Census of Agriculture)

**Timestamp:** 13 December 2026, ~15:00 UTC.

The build book's next milestone needs county-level dairy-cattle presence for the "counties with
cattle, no monitoring" coverage layer. Options checked live:

1. **NASS QuickStats API** — the canonical source, but requires an API key (registration
   impossible mid-event). Rejected.
2. **NASS AgCensus publication pages** — county tables exist as PDFs per state; 50-state
   scraping is slow and brittle. Rejected.
3. **Esri Living Atlas "USDA Census of Agriculture 2022 – Cattle Production"** — NASS's county
   census data as a public feature service (`services.arcgis.com`, no key, no auth), with
   `GEOID` + `CATTLE_COWS_MILK_INV` + operations + all-cattle/beef inventories. **Chosen.**
   `scripts/h5watch_cattle_ingest.py` pulled all 3,126 county records.

Verification: all-cattle sum 87.9M ≈ the published 2022 census total (~87M); Tulare County, CA
confirmed at 480,992 milk cows (the known #1 US dairy county); top-8 counties are all real dairy
geography (Tulare/Merced/Stanislaus/Kings/Kern CA, Gooding ID, Weld CO). Census suppression is
real and respected: Esri encodes it as `-999`, normalized to null — 1,606 counties carry no
publishable milk-cow number, so county sums (8.6M milk cows visible) sit below the national
total (9.4M) by design, not by error.

# Coverage layer: dairy-cattle threshold ≥500 cows, states only

The build book says "counties with cattle." Implemented as **milk cows ≥ 500 (2022 census)**:
every one of the 1,237 APHIS livestock cases is "Dairy Milking Cows," so the H5 risk surface
this project tracks is dairy, not beef — and a ≥0 threshold would paint nearly every rural
county orange, burying the story. At ≥500: 701 US-state counties are dairy country, 174 sampled,
**527 unsampled (75%), covering 5,265,507 milk cows**. Territories excluded (the CDC window and
map geometry are states + DC); label count and drawn polygons match exactly at 527 after the
fix (three PR municipios initially mismatched the us-atlas geometry, which exposed the issue).
Layer: orange fill (#e8590c, pane below the choropleth so it never covers a sampled county's
colors), toggleable, counted in its own label. **Tulare County, CA — the largest dairy county
in the United States — has zero wastewater samples in the window.** That is the headline.

# County detail page (county.html)

**Timestamp:** 13 December 2026, ~15:10 UTC.

One static page, `county.html?fips=` — any US county, data embedded (~176 KB, no server, no
CDN dependency). Contents: the county's 13-week wastewater series and the state's cumulative
APHIS dairy confirmations on one shared time axis (the dual timeline — county signal on top,
state dairy status below, because APHIS publishes by state and the page says so rather than
faking county-level dairy data); the watch score with the same visible weights as the signal
board (Dallas TX computes 61 = 6 rate + 25 recency + 20 base + 10 dairy, matching the board);
dairy-cattle census numbers with suppression marked; and five evidence links — including a
**live Socrata deep link per county** (verified during the build: Dallas returns exactly the
182 rows the table claims; Tulare returns zero rows, which is itself the evidence). Blind-spot
counties get the full-page treatment: BLIND SPOT badge, "no samples in the window" timeline,
state APHIS context, and the honest framing that no signal is reported because nobody is
sampling. The map drill-down: click any sampled or dairy-cattle county (tooltip says so) →
its detail page. Verified in headless browser: Dallas, Tillamook, Cook IL (non-dairy state),
Tulare, invalid FIPS, missing FIPS, 375px mobile (no overflow, cards collapse to 2 columns).
