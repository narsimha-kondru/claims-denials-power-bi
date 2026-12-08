# Healthcare Claims Denials Dashboard (Power BI)

![Overview page](screenshot_overview.png)
![Root cause page](screenshot_root_cause.png)

## Business problem
A group of clinics was losing revenue to denied insurance claims. The goals were to:
1. measure the **denial rate** and its trend
2. find the main **root causes** of denials
3. identify **high-risk payers**
4. check whether a new **front-desk registration checklist** (introduced June 2026) reduced denials

> **Data:** a **synthetic dataset** (5,992 clean claims, Jan 2025 – Nov 2026) that I created for practice, modelled on my 6 years of experience in US healthcare billing. No real patient or company data is used.

## Tools and skills
- **Power Query:** removed duplicates, removed incomplete rows, set data types, promoted headers, and replaced inconsistent payer names with a lookup table
- **Data modelling:** star schema (1 fact table, 3 dimension tables and a DAX date table, with one-to-many relationships). Date table marked, months sorted by a YearMonth key
- **DAX:** 12 measures using CALCULATE, DIVIDE, COUNTROWS, AVERAGEX + FILTER + DATEDIFF, DATEADD (month-over-month) and REMOVEFILTERS
- **Visuals:** KPI card, trend line, bar and clustered bar charts, donut, heat-map matrix, cross-filtering, insights panel

## Data cleaning
| Step | Rows |
|---|---|
| Raw data | 6,025 |
| After removing duplicate claim IDs | 6,000 (**25 duplicates** removed) |
| After removing rows with missing billed amounts | **5,992** (**8 incomplete rows** removed) |

- Removed **25 duplicate claims**, which would have double-counted revenue and denials
- Removed **8 rows with missing billed amounts**, because the claims were incomplete
- Payer names were spelled inconsistently ("Medicare" vs "medicare", "UNITYCARE HEALTH"). I removed the free-text column and used the **payer lookup table** as a single source of truth

## Headline numbers
| KPI | Value |
|---|---|
| Total claims | 5,992 |
| Denial rate (initial) | **17.24%** |
| Collection rate (paid ÷ billed) | 66.89% |
| Recovered through appeals | **$142.4K** |
| Appeal success rate | 54.87% |
| Average days from submission to payment | 31.5 |

## Key insights
1. **The checklist worked.** The denial rate fell from **19.4%** (Jan 2025 – May 2026) to **11.1%** (Jun – Nov 2026).
2. The biggest driver was **"Missing or invalid patient information"**: the top denial reason overall (460 claims). It fell from **9.49% to 2.51%** of claims after the checklist, a **74% reduction**. Other reasons stayed roughly flat.
3. **UnityCare Health** has the highest denial rate (**25.6%** vs 17.2% overall). Unlike the other payers, its top reason is **"Prior authorisation missing"** (90 denied claims), which the registration checklist does not address.
4. Appeals recovered **$142.4K**, with a 55% success rate, so appealing denied claims is worth the effort.

## Recommendations
1. **Add a pre-visit authorisation check for UnityCare patients:** confirm that prior authorisation is approved and that the treatment is covered by the patient's plan before the appointment.
2. **Track UnityCare's denial rate monthly** after the change, to measure the impact (the target is to bring it in line with other payers, around 15%).
3. Keep the registration checklist and monitor "missing patient information" denials so the gain isn't lost.

## Dashboard pages
- **Overview:** KPI card, denial rate by month, claims by status, denial rate by payer
- **Root Cause Analysis:** denied claims by reason, before vs after the checklist by reason, payer × reason heat map, key insights and recommendations

## Files
- `Claims_Denials_Dashboard.pbix`: the Power BI file
- `Claims_Denials_Dashboard.pdf`: PDF export of both pages
- `data/`: CSV files (claims, payers, providers, denial_reasons)
