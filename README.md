# H5 Watch — after the headlines

**The bird flu story left the front page. The virus never left.**

A live county-level watch of avian-influenza A(H5) signals in US wastewater, joined with
dairy-outbreak status — the two public feeds the agencies publish separately and nobody crosses.

Built for the **Blind Spot Hackathon 2026** (key phrase: *"After the headlines — build for a problem
that left the news but never got solved. Your project has to connect to it."*).

Live site: https://tasbil-razaguthub.github.io/h5-watch/map.html

## How I found this problem

In November 2026 I ran a structured opportunity scan across the hackathon's ten zones, verifying
datasets with live API calls before believing them. Three zones survived. Pledge-monitoring zones
dropped (monitoring pledge fulfilment credibly needs legal expertise); research infrastructure
dropped (a slower but more authoritative alternative exists); bad-defaults / locked-up-data /
hidden-pollution dropped (fear that such tools don't get widely adopted). Surviving scores:
languages software forgot (4), biosecurity signals (4), rare-disease tooling (3).

The assistant's strategy report ranked a research-integrity tool second; I passed on it for the
authority reason and kept H5 Watch as my second pick. The kickoff phrase licensed exactly this zone:
avian flu had the headline year (2024: first-ever dairy-cattle cases, milk safety scare, worker
infections, record egg prices), the fade (2025: coverage thinned as detections dropped), and the
unsolved ending (a still-growing outbreak — 1,790 dairy herds to date — with a rising wastewater
signal now). So I built it.

## Importance

209 A(H5) wastewater detections in the last 90 days across 44 counties;
400 counties in 45 states actively sampled, covering 53.1M
people served. 26,000 licensed dairy herds nationally, 1,790 infected since March 2024 (6.9%);
46 of 76 human US cases link to dairy herds; 3 deaths. The join matters at the county unit, where
response decisions actually happen.

## Neglectedness

Each agency publishes its half; nobody is accountable for the join. CDC's own H5 view is
site-level national trends; WastewaterSCAN is national trends; COVIDPoops19 maps coverage.
No public tool crosses the county-coded A(H5) wastewater signal with dairy-outbreak status.
Verified with a live pull during the event (13 Dec 2026, 00:10 UTC): 10,474 samples
in 90 days straight from data.cdc.gov's mtpu-urpp feed — no cache, no prepared data.
Quantified during the event: of 701 US-state counties with ≥500 milk cows (2022 Census of
Agriculture), **527 (75%) have zero wastewater samples in the 13-week window** — 5.27 million
milk cows, including Tulare County, CA, the largest dairy county in the United States.

## Tractability

Two public feeds, an aggregate-and-join, a transparent watch score with visible weights, a
filterable county signal board, and drill-down detail. Built solo in the event window as a
static site with zero external dependencies. The signal board (`index.html`) carries the
county table; `map.html` renders four toggleable layers (detection choropleth, sampling
coverage, dairy-cattle-without-monitoring blind spots, APHIS dairy-state overlay) over a
week slider; `county.html?fips=` is the drill-down: a dual timeline (county wastewater on
one axis, state APHIS dairy confirmations on the other) plus click-through evidence links —
including a live Socrata query per county, so every number is one click from its raw rows.

## Limits (named before the judges find them)

1. **Source ambiguity** — a wastewater detection doesn't distinguish human vs animal origin
   (milk, waste). Next: cattle-density and milk-shed weighting.
2. **Coverage bias** — sampling frequency varies; rural dairy counties are least covered; absence
   of signal ≠ absence of virus. The coverage-audit view shipped: the map's orange layer marks
   dairy-cattle counties with zero samples. Census county cattle values are suppressed (D) where
   farms could be identified from them; 1,606 counties carry no milk-cow number.
3. **State-level join** — APHIS confirms herds by state, so the dairy half is a state flag today.
   Next: county-level premises parsing.
4. **One snapshot** — a single live pull, not continuous monitoring. Next: scheduled weekly
   refresh with change alerts.

## Declarations

- **AI tools:** an AI assistant (agent mode) was used for research compilation across the ten
  zones, code generation under my direction during the event, and document assembly. Problem
  selection, source verification from my own network (the APHIS and Orphanet page clicks on
  10 Dec 2026), and the final read of every submitted answer were mine.
- **Pre-existing code:** none. All project code was written during the event after the kickoff
  phrase was published; the repository began genuinely empty. Pre-event preparation was research
  documents only.
- **Data freshness:** every number on the site is either from the live CDC pull of 13 Dec 2026
  (event window) or carries its citation and access date on the site's evidence log.

## Evidence log

On the site's Evidence section: ten sources with URLs, what each verified, and access dates —
CDC feed, CDC situation summary, CIDRAP reports, APHIS announcement, AVMA dairy list, CRS, the
CUNY/AJPH survey, and the two pages verified by my own clicks.

## Demo video

Unlisted YouTube link added at submission time.
