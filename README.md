# The Retail Chronicle: The Case of the Missing Second Sale

**An interactive data story about why most first-time shoppers at a UK online gift retailer never come back for a
second order, told as a detective's case file.**

Live dashboard: **<https://retailchronicle.perfectionists.me>**

Entry for the **DataVista** data visualisation competition. The dashboard is drawn as a black-and-white graphite
sketchbook: you explore the evidence (KPIs, a time-to-second-purchase survival curve, customer acquisition, cohort
retention and cancellations) across paged case files, then solve five short data puzzles to close the case.

---

## The case in numbers

From the [validation report](summary/validation_report.md), recalculated from the raw data:

| Finding | Value |
|---|---|
| Net merchandise sales, Dec 2009 to Dec 2011 | £18.93 million from 5,852 identifiable customers |
| First-time customers who bought again within 180 days | 53.3% (3,258 customers with a full 180-day window) |
| Median time to a second purchase (Kaplan-Meier) | 140 days |
| Customers first seen in Sep-Nov who returned within 180 days | 45.1%, against 56.6% for other months (z = 5.96) |
| Sep-Nov first baskets with a Christmas item | 51.5%, against 7.3% in other months |
| Cancelled merchandise | £716k, 3.65% of gross sales; two bulk same-day cancellations make up £246k |

The one-page brief is [summary/Retail_Chronicle_Insight_Summary.pdf](summary/Retail_Chronicle_Insight_Summary.pdf).

## Data

- **Source:** UCI *Online Retail II* (two worksheets, 2009-2010 and 2010-2011): 1,067,371 invoice lines from
  2009-12-01 to 2011-12-09, 43 countries, prices in GBP.
- **Cleaning:** 34,335 exact duplicate lines excluded from metrics; every line put in exactly one category (sale,
  cancellation, negative-quantity stock correction, zero price, non-merchandise such as postage or fees), so
  nothing is counted twice.
- **Key rules:** a second sale is a purchase on a later day; journeys start from 2010-03-01 with 180 days of
  follow-up; a customer's country is the country of their first invoice; survival curves are right-censored at
  2011-12-09.
- **Small groups:** some country filters (EIRE, Netherlands) have too few customers for a survival estimate, and
  the dashboard says so instead of drawing one.

Every rule, count and reconciliation is in [summary/validation_report.md](summary/validation_report.md).

## Repository map

This repository holds the **built static site** that GitHub Pages serves. It has no build step.

```
retailchronicle/
├── index.html                  Page shell; loads the bundled app from assets/
├── assets/
│   ├── index-<hash>.js         The dashboard (React, bundled and minified)
│   └── index-<hash>.css        Styles
├── data/                       Pre-computed figures the app fetches at start-up
│   ├── metadata.json           Source, date range, cleaning counts, rules and filter options
│   ├── executive_metrics.json  KPI cards, per country filter and period
│   ├── survival_curve.json     Time-to-second-purchase curves (Kaplan-Meier), per filter
│   ├── acquisition_trends.json New customers per month
│   ├── cohort_retention.json   Retention by first-purchase cohort
│   ├── seasonal_analysis.json  Sep-Nov versus other-month cohorts
│   ├── basket_analysis.json    First-basket size and content
│   ├── product_associations.json  Products bought together
│   └── reversal_analysis.json  Cancellations, bulk cancellations, stock corrections
├── summary/
│   ├── Retail_Chronicle_Insight_Summary.pdf  One-page brief (downloadable from the dashboard)
│   └── validation_report.md    How every figure was checked
├── CNAME                       Custom domain for GitHub Pages
└── .nojekyll                   Serve files as they are (no Jekyll processing)
```

**How the page loads:** `index.html` loads `assets/index-<hash>.js`, which fetches each file in `data/` with a
relative path (`./data/<name>.json`). So the site works from any folder or domain, but not when opened directly
from disk.

## Run it locally

```bash
git clone https://github.com/AdhityaSreenivas/retailchronicle.git
cd retailchronicle
python3 -m http.server 8000
```

Then open <http://localhost:8000>. A local web server is needed because browsers block `fetch` on `file://` pages.

## Deployment

GitHub Pages serves the `main` branch from the repository root. `CNAME` points it at
`retailchronicle.perfectionists.me`; the DNS record is a CNAME to `adhityasreenivas.github.io`. Any push to
`main` republishes the site within a minute or two. Keep `CNAME`, `.nojekyll`, `index.html`, `assets/` and
`data/` at the root, or the live site breaks.

## Updating the figures

Replace a file in `data/` with one that keeps the same keys and shape; the page picks it up on the next load.
Changing the layout or the story needs the React source, which is not in this repository.
