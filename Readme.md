# Retail customer retention and sales analysis

**Repository** `retail-retention-analysis`
**Status** Phase 1 in progress (see [Project status](#project-status))

This project investigates repeat purchasing, customer value and sales volatility for a UK-based online giftware retailer. The intended audience is a CRM manager deciding which customers to prioritise and a commercial analyst monitoring sales and cancellations.

## Dataset

[UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) · 1,067,371 transaction lines · 8 columns · 43.5 MB download · 1 December 2009 to 9 December 2011.

The workbook has two annual sheets. The fields are invoice number, stock code, product description, quantity, invoice timestamp, unit price in GBP, customer number and country. UCI describes the data as all transactions of a UK-based, non-store online retailer that mainly sells all-occasion giftware, and notes that many customers are wholesalers. The published schema contains no customer names, emails, phone numbers or street addresses. Customer numbers stay local, and only aggregated results are published.

**Attribution** Daqing Chen (2012), *Online Retail II*, UCI Machine Learning Repository, [DOI 10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This project combines and cleans the source worksheets and derives customer and sales metrics.

## Business questions

1. **Customer value (Phase 1).** Which customer segments contribute the most net merchandise sales, and which previously high-value customers have gone quiet? Use recency, frequency and monetary value (RFM). Frequency is the number of distinct purchase invoices. The observation cutoff and segment thresholds are defined in the notebook.
2. **Repeat purchasing (Phase 2).** How does repeat purchasing vary by first observed purchase month? Build cohorts and compare month-one and month-three repeat rates only where those follow-up months are fully observed. Interpret the oldest cohorts with care, because earlier purchases fall outside the data window. Report a simple confidence interval for the repeat rates being compared.
3. **Sales drivers (Phase 2).** What drives changes in weekly and monthly net merchandise sales? Break down gross sales and returns or cancellations by country and product, and test two simple weekly forecast baselines on held-out weeks.

## Scope and phases

| Phase | Timing | Scope |
| --- | --- | --- |
| 1 | Week 3 | Load, audit, clean, classify lines, reconcile monthly gross and net sales, RFM segments (question 1) |
| 2 | Week 4 | Cohorts and repeat rates (question 2), sales breakdown and forecast baselines (question 3), final charts, `findings.md`, reusable cleaning script, final README |
| Optional | If time allows | A DuckDB SQL layer for the joins and metrics |

## Cleaning rules

| Check | Rule |
| --- | --- |
| Missing customer number | Keep otherwise valid lines in sales totals. Exclude them from RFM and cohorts. Report coverage by rows and by sales value. |
| Missing product description | Use the most common valid description for that stock code, with an alphabetical tie-break. Use "Unknown" when none exists. |
| Exact duplicates | Check within each sheet and across the sheet boundary. Remove confirmed overlap between the sheets while preserving within-sheet multiplicity. Flag within-sheet repeats and quantify how removing them would change the sales totals. |
| Data types | Parse invoice timestamps and numeric values. Keep invoice, stock and customer keys as strings. Log parsing failures before excluding them from affected metrics. |
| Returns, cancellations and adjustments | Use the invoice prefix and the quantity sign together. Track valid negative merchandise lines separately and subtract their value from gross merchandise sales. Review conflicting signs, zero or negative prices, postage, fees and adjustments separately. |
| Outliers | Inspect extreme line values and quantities at invoice level. Retain valid bulk purchases, document exclusions and show how results change when unusually large invoices are excluded. |

## Data model and metrics

**Line types.** Every line is classified once:

| Type | Definition |
| --- | --- |
| `sale` | Positive quantity, positive price, invoice is not a cancellation |
| `return` | Negative quantity, positive price, invoice starts with C |
| `non_product` | Stock code is not a normal product code (postage, fees, manual entries and similar) |
| `adjustment_review` | Anything else, reviewed separately |

**Metrics**
- **Gross merchandise sales** = sum of `sale` line values (quantity × price).
- **Net merchandise sales** = gross merchandise sales minus the absolute value of `return` lines, booked on their recorded dates. Returns are not matched back to the original invoice, which is a limitation.
- **Complete months** for reporting: December 2009 to November 2011. December 2011 is only partly covered.
- **Weekly forecast check:** two baselines, (a) last week's value and (b) the trailing four-week mean, each producing rolling one-week-ahead predictions for the last eight complete weeks. Compare them using mean absolute error. These weeks fall in the pre-Christmas peak, so weak baseline performance is expected and is reported as a limitation, not hidden.

**Joins.** Lookup tables for products and customers have one row per key. Before and after every join, check key uniqueness, unmatched keys, row counts and line-value sums.

## Raw audit

Filled in from my own notebook run. Nothing here is published until it has been reproduced.

| Check | Result |
| --- | ---: |
| Rows in the two sheets combined | 1,067,371 (matches the UCI listing) |
| Rows per sheet | 2009–2010: 525,461; 2010–2011: 541,910 |
| Overlap window between sheets | 2010-12-01 08:26 to 2010-12-09 20:01 |
| Missing customer number | 243,007 (22.8%) |
| Missing product description | 4,382 (0.4%) |
| Exact repeated rows after the first occurrence | 34,335 |
| Negative quantity | 	22,950 |
| Zero unit price | 6,202 |
| Negative unit price | 5 |

## Cleaning log

| Step | Rows affected | Sales value affected | Decision |
| --- | ---: | ---: | --- |
| Unparseable date, quantity or price | 0 | £0 | No records required removal. |
| Cross-sheet overlap removed | 22,523 | £377,488.45 | Removed matching records from the second sheet to prevent double-counting. |
| Within-sheet repeats kept and flagged | 11,812 | £57,092.82* | Retained because identical transaction lines may represent legitimate purchases. |
| Adjustments under review | 5,938 | £0.00 | Excluded from merchandise sales pending further review. |

## How to run (Google Colab)

1. Open `notebooks/retail_analysis.ipynb` in Google Colab (File, then Open notebook, GitHub tab).
2. Run the setup cell. It mounts Google Drive and creates `data/raw`, `data/processed` and `charts` folders.
3. Run the download cell, or download the zip from the UCI page and upload `online_retail_II.xlsx` to `data/raw`.
4. Run the remaining cells in order. The first load of the Excel file takes a few minutes. It is then cached as Parquet.

Requirements: `pandas`, `numpy`, `matplotlib`, `openpyxl` and `pyarrow`, all available in Colab.

## Repository structure

```
retail-retention-analysis/
├── README.md
├── findings.md
├── notebooks/
│   └── retail_analysis.ipynb
├── charts/
└── data/            (ignored by git: raw data, processed tables, customer-level outputs)
```

## Deliverables

- `notebooks/retail_analysis.ipynb` covering validation, cleaning, joins, metrics and charts.
- Four charts in `charts/`: monthly gross and net sales, sales by RFM segment, a cohort retention heatmap, and weekly actuals versus forecast baselines.
- `findings.md` with three quantified findings, the decision each supports and any limitations.
- This README with setup instructions, data attribution, metric definitions and the cleaning log. The raw workbook and customer-level outputs are listed in `.gitignore`.

## Project status

**Phase 1 (Week 3)**
- [ ] Colab notebook and repository set up
- [ ] Data loaded and cached, row counts match UCI
- [ ] Raw audit reproduced with my own numbers
- [ ] Types fixed, descriptions filled, sheet overlap removed, repeats flagged
- [ ] Lines classified and outliers inspected
- [ ] Monthly gross and net sales reconciled
- [ ] RFM segments built and thresholds documented

**Phase 2 (Week 4)**
- [ ] Cohort repeat rates with confidence intervals
- [ ] Sales breakdown by country and product
- [ ] Weekly forecast baselines evaluated
- [ ] Reusable cleaning script
- [ ] Four charts, `findings.md` and final README

## Limitations

To be completed with results. Known so far:
- The data covers one UK retailer over two years, so findings may not generalise.
- Only two Christmas seasons are observed, which limits any seasonal conclusions and forecasts.
- Returns are not linked to their original invoices.
- Lines without a customer number are excluded from RFM and cohorts. Coverage is reported by rows and by sales value.
- The oldest cohorts include customers whose earlier purchases fall before the data window.
- Many customers are wholesalers, so a small number of very large invoices can influence totals.
