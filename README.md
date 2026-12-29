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
- **Files:** `raw/*.json` are the untouched API responses (one per indicator, `date=2000:2025`),
  not committed in this repository.
- **Caveats:** `WLD` is the World Bank's world aggregate, not a country, and is labelled as such
  everywhere it appears. 2025 values are the latest published figures and may still be revised.
  Missing years are gaps, not zeros.

## Build

`index.html` is the published output: a single file with the data embedded, no network at view time.
The generator and the verification script that produced it are not in this repository, so the page
cannot be rebuilt and the assertion count recorded when it was built cannot be reproduced here.
