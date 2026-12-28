# Egypt & MENA macro monitor

A one-screen macro ledger for Egypt, Morocco, Türkiye, Saudi Arabia, Jordan, the UAE and the
World Bank aggregate, 2000-2025. Five World Development Indicators (GDP growth, CPI inflation,
unemployment, GDP per capita, current account balance) drive a row of four KPI plates, a
period-by-period bridge (waterfall) of the focus country, a stacked share-of-output area built
from population x GDP per capita, a ranked bar chart with values inside the bars, and a ledger
table with inline sparklines, share bars and rank pips. Measure tabs and country chips filter
every panel; `?ind=&cs=&y0=&y1=&focus=` deep-links any state.

Visual preset: warm paper, hairline rules, small-caps labels, serif figures, forest/ochre/rust/slate.

## Data

- **Source:** World Bank Open Data, World Development Indicators API — <https://data.worldbank.org>
- **Licence:** CC BY 4.0 (attribution required, redistribution and commercial use permitted)
- **Retrieved:** 28 December 2026
- **Files:** `raw/*.json` are the untouched API responses (one per indicator, `date=2000:2025`).
- **Caveats:** `WLD` is the World Bank's world aggregate, not a country, and is labelled as such
  everywhere it appears. 2025 values are the latest published figures and may still be revised.
  Missing years are gaps, not zeros.

## Build

`python3 build.py` reads `raw/*.json`, writes `index.html` (single file, data embedded, no network
calls at view time). Charts are hand-built SVG from `../_kit/kit.js`; there are no chart libraries
and no external requests.

## Checks run

`python3 test.py` recomputes every figure from `raw/*.json` and compares it with the rendered DOM
in headless Chrome, across three filter states (default; `?ind=1&cs=EGY,MAR,TUR`;
`?ind=3&y0=2010&y1=2020`). 29 assertions, 0 failures: KPI plate values and deltas, one waterfall
bar and label per period step, six stacked area bands, ranked bars with inside value labels,
ledger rows with matching value/delta and one inline sparkline each, plus a horizontal-overflow
check at 1440x900 and 390x844.
