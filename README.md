# Mortgage Trading Analysis — Power BI Case Study

A 5-page Power BI report built around a realistic mortgage trading desk scenario. The task: identify a population of loans to sell, evaluate bids from counterparties, and execute the best trade. This wasn't a tutorial — it was a workflow. Every page had a decision attached to it.

Built as the capstone case study for the [Mortgage Trading Analysis in Power BI](https://www.datacamp.com/courses/case-study-mortgage-trading-analysis-in-power-bi) course on DataCamp.

---

## The Scenario

A mortgage originator needs to sell a pool of closed loans to free up capital. As the junior trader on the desk, you're responsible for:

1. Identifying which loans qualify for trading based on audit and custody status
2. Running a benchmark test to validate pricing
3. Comparing counterparty bids across price, trade amount, and premium
4. Building a pricing model grounded in borrower credit profile (FICO)
5. Recommending a trade execution

---

## Dashboard Pages

### Page 1 — Loan Pipeline & Trade Status

![Loan Status](screenshots/loan-status.png)

- Full loan detail table: balance, payment dates, principal balance, and trade status
- Status slicer filters across: Closed - Ready to Trade, In Audit, Needs Audit, File Sent to Custodian, Audit Complete
- Total current balance: **$1,519,020,351** | Total principal balance: **$1,516,128,728**
- Pie chart breakdown of the loan pool by trade status:
  - Ready to Trade: **60.35%**
  - File Sent to Custodian: **17.94%**
  - In Audit: **9.74%**
  - Audit Complete: **7.25%**
  - Needs Audit: remainder

### Page 2 — Trade Analysis Details

![Trade Analysis](screenshots/trade-analysis.png)

- Loan-level table with UMBS price, counterparty, market price, benchmark test result, trade amount, and trade premium
- Key metrics:
  - Average Price: **102.50**
  - WA Price: **98.64**
  - Benchmark test pass rate: **35.98% True** / 64.02% False (pie chart)
- Total trade amount across visible loans: **$1,495,447,467**
- Total trade premium: **($20,681,261)** — negative premium flagged for review
- All shown counterparties: `storgan_manley`, `pj_logan`, `bank_of_americans`

### Page 3 — Counterparty Execution Summary

![Trade Execution](screenshots/trade-execution.png)

- Bar chart: Trade Amount by Counterparty
  - storgan_manley: **$143M** (largest)
  - bank_of_americans: **$97M**
  - pj_logan: **$65M**
  - golden_sachs: **$43M**
- Execution detail table (1,146 loans total):

| Counterparty | Loans | Principal Balance | WA Price | Trade Amount | Trade Premium |
|---|---|---|---|---|---|
| storgan_manley | 474 | $137.9M | 103.44 | $142.6M | $4,742,281 |
| bank_of_americans | 323 | $94.4M | 103.06 | $97.3M | $2,892,426 |
| pj_logan | 217 | $62.7M | 104.10 | $65.2M | $2,566,879 |
| golden_sachs | 132 | $41.6M | 103.43 | $43.1M | $1,426,497 |
| **Total** | **1,146** | **$336.6M** | **103.45** | **$348.2M** | **$11,628,083** |

- Market share stacked bar: storgan_manley leads at **40.78%** of trade premium

### Page 4 — Loan Audit Timeline

![Loan Balances](screenshots/loan-balances.png)

- Detail table per loan: closing date, in-audit date, audit complete date
- Sample entries confirm typical audit cycle of ~2–3 weeks from closing to audit completion
- Loans still in audit (no audit_complete date) clearly visible for follow-up

### Page 5 — Pricing Recommendation & Key Influencers

![Profile Analysis](screenshots/profile-analysis.png)

KPI cards across the top:

| Metric | Value |
|---|---|
| Scheduled Principal Balance | $1.52bn |
| Total Loan Revenue | $11.75M |
| Loan Gross Profit | $11.69M |
| Loan Profit Margin | 0.771% |
| Sum of Target Profit | $75.96M |
| Target Profit Margin | 5% |

- Key Influencer visual: FICO score > 723 drives price up by **+0.79** on average; Loan-to-Value ratio going up 0.17 adds **+0.04**
- Pricing recommendation (written analysis panel):
  - Borrowers with FICO > 760 generate margins **72 bps higher** — lower their price to stay competitive
  - Borrowers with FICO ≤ 711 are priced **85 bps lower** — raise pricing to correct the margin gap
  - Conclusion: implement tiered pricing bands by credit score; fee decreases as FICO increases

---

## Data Model & DAX Highlights

- Calculated columns for trade status classification and audit pipeline stage
- DAX measures: WA Price %, Loan Profit Margin, Trade Premium, Target Profit
- Key Influencer visual powered by FICO bin segmentation (650 or less → 650–668 → 668–702 → 702–723 → 723+)
- Benchmark test logic comparing UMBS price against market price per loan
- Counterparty share calculation for trade premium distribution

---

## Files

```
├── Mortgage_Trading_Analysis.pbix
├── Mortgage_Trading_Analysis.pdf
├── README.md
├── .gitignore
├── certificate/
│   └── certificate.pdf
├── datasets/
│   ├── loan_balances.xlsx
│   ├── loan_bids.xlsx
│   ├── loan_data.xlsx
│   ├── loan_status.xlsx
│   ├── target_profit.xlsx
│   ├── umbs_prices.xlsx
│   └── Metadata - Case study_ Mortgage Trading Analysis in Power BI.pdf
└── screenshots/
    ├── loan-status.png
    ├── trade-analysis.png
    ├── trade-execution.png
    ├── loan-balances.png
    └── profile-analysis.png
```

---

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) — free
2. Clone the repo
3. Place the dataset files in `/datasets/` and refresh the data source paths in Power BI if needed
4. Open `Mortgage_Trading_Analysis.pbix`

---

## Course

[Case Study: Mortgage Trading Analysis in Power BI](https://www.datacamp.com/courses/case-study-mortgage-trading-analysis-in-power-bi) — DataCamp