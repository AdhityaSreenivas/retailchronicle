# Validation report: The Retail Chronicle

Generated 2026-12-21T21:17:36 from `Online_Retail_II_Dataset.xlsx`.

## 1. Source data

| Check | Result |
|---|---|
| Worksheets combined | Year 2009-2010, Year 2010-2011 |
| Rows in Year 2009-2010 | 525,461 |
| Rows in Year 2010-2011 | 541,910 |
| Rows combined | 1,067,371 |
| Date coverage | 2009-12-01 07:45:00 to 2011-12-09 12:50:00 |
| Exact duplicate rows (flagged, excluded from metrics, kept in file) | 34,335 |
| Malformed rows (bad date, quantity or price) | 0 |
| Sales lines with no Customer ID | 22.6% (counted in sales, not in customer metrics) |
| Countries with sales | 43 |
| Negative prices | 5 lines (all 'Adjust bad debt' entries, classed as accounting adjustments) |
| Cancellation invoices (prefix C) | 8,292 invoices, 19,494 lines |

## 2. Line categories (mutually exclusive)

| Category | Lines |
|---|---|
| merch_sale | 1,003,338 |
| excluded | 34,335 |
| merch_cancellation | 17,914 |
| non_merch | 5,821 |
| merch_negative_qty | 3,392 |
| merch_zero_price | 2,571 |

Sales and cancellations are separate categories, so a cancelled line is never also counted as a sale or as a negative-quantity line: nothing is double-counted.

## 3. Non-merchandise codes

| Code | Class | Example description | Lines |
|---|---|---|---|
| POST | postage | POSTAGE | 2,086 |
| DOT | postage | DOTCOM POSTAGE | 1,425 |
| M | manual adjustment | Manual | 1,392 |
| C2 | postage | CARRIAGE | 277 |
| D | discount | Discount | 173 |
| S | samples | SAMPLES | 101 |
| BANK CHARGES | fees | Bank Charges | 100 |
| ADJUST | accounting adjustment | Adjustment by john on 26/01/2010 16 | 67 |
| AMAZONFEE | fees | AMAZON FEE | 36 |
| GIFT_0001_30 | gift voucher | Dotcomgiftshop Gift Voucher £30.00 | 29 |
| GIFT_0001_20 | gift voucher | Dotcomgiftshop Gift Voucher £20.00 | 29 |
| PADS | other | PADS TO MATCH ALL CUSHIONS | 19 |
| CRUK | fees | CRUK Commission | 16 |
| GIFT_0001_10 | gift voucher | Dotcomgiftshop Gift Voucher £10.00 | 16 |
| TEST001 | test | This is a test product. | 15 |
| GIFT_0001_50 | gift voucher | Dotcomgiftshop Gift Voucher £50.00 | 8 |
| GIFT_0001_40 | gift voucher | Dotcomgiftshop Gift Voucher £40.00 | 7 |
| B | accounting adjustment | Adjust bad debt | 6 |
| GIFT_0001_80 | gift voucher | Dotcomgiftshop Gift Voucher £80.00 | 4 |
| ADJUST2 | accounting adjustment | Adjustment by Peter on Jun 25 2010 | 3 |

## 4. Rules used

| Rule | Setting |
|---|---|
| second_sale | later_day |
| journey_start | 2010-03-01 |
| follow_up_days | 180 |
| season_months | [9, 10, 11] |
| customer_country | country of first observed invoice |
| 180-day conversion population | first observed between 2010-03-01 and 2011-06-12 (full 180-day follow-up) |
| Survival | Kaplan-Meier (lifelines), right-censored at 2011-12-09; customers who have not returned are censored, not lost |

## 5. Reconciliation with earlier reported figures

| Measure | Earlier figure | Recalculated | Status |
|---|---|---|---|
| Combined line items | 1,067,371 | 1,067,371 | match |
| Net merchandise sales (GBP) | 18,930,000 | 18,927,420.9 | match |
| Identifiable customers | 5,852 | 5,852 | match |
| Completed merchandise invoices | 39,516 | 39,516 | match |
| Eligible first-observed cohort (180-day window) | 3,258 | 3,258 | match |
| Second purchase within 180 days (%) | 53.3 | 53.3 | match |
| Back by day 90, same cohort (%) | 38.0 | 38.0 | match |
| Return by day 180 if still waiting at day 90 (%) | 24.7 | 24.7 | match |
| Median gap among repeaters, all customers (days) | 63 | 63.0 | match |
| Kaplan-Meier median time to second purchase (days) | 140 | 140.0 | match |
| Sep-Nov cohort 180-day rate (%) | 45.1 | 45.1 | match |
| Other-month cohort 180-day rate (%) | 56.6 | 56.6 | match |
| Sep-Nov first baskets with a 'Christmas' item (%) | 51.5 | 51.5 | match |
| Other-month first baskets with a 'Christmas' item (%) | 7.3 | 7.3 | match |
| 31+ item first basket 180-day rate (%) | 61.0 | 60.9 | match |
| 1-5 item first basket 180-day rate (%) | 42.0 | 42.3 | match |
| Cancelled merchandise value (GBP) | 716,000 | 716,425.97 | match |
| Cancellations as % of gross merchandise sales | 3.6 | 3.65 | match |
| Two bulk same-day cancellations (GBP) | 246,000 | 245,653.2 | match |
| Remaining cancellations (GBP) | 470,000 | 470,772.77 | match |
| Negative-quantity merchandise lines (non-cancelled) | 3,391 | 3,392 | match |

## 6. Corrections and notes

- **Median gap**: 63 days is the median among all 5,852 customers who returned. Inside the journey cohort (first seen from March 2010) it is 64.5 days. The dashboard shows the all-customer figure and labels it.
- **Kaplan-Meier median (140 days)** is a different measure: the day by which half of all first-observed customers are estimated to have returned, censoring included.
- **Cancellation concentration**: an earlier note said 10 products hold 43% of cancelled value. That share was driven by the two bulk orders. Without them the top 10 products hold 14.7% and cancellations are spread over 2,885 products.
- **Negative-quantity lines**: 3,392 lines (earlier count 3,391; one bad-debt line is now classed as an accounting adjustment elsewhere). All have price 0, so they are stock corrections, not returns.
- **Bulk cancellations** are kept in the primary total. A sensitivity figure without them is shown next to it.
- **Seasonal difference** of 11.5 points: two-proportion z = 5.96, p = 2.56e-09.
- **First-observed** customers are the first identifiable purchase in this data, not proven first-ever purchases.
- **Small samples**: some country filters (EIRE 3 customers, Netherlands 22) are too small for survival estimates; the app says so instead of plotting.
