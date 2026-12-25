# Ride-Sharing Analytics Capstone

End-to-end data analytics project analyzing **5,200 rides**, **320 drivers**, **1,200 user rows (602 unique IDs)**, **2,200 payment records**, and **240 support tickets** (Jan–Jul 2025) using **Excel**, **MySQL 8.0**, and **Power BI**.

## Repository Structure
- `Rides_capstone.xlsx` — Cleaned tables, pivot analyses, and data-quality log (`excel_findings`)
- `rides_capstone_sql(queries).pdf` — Practice queries (Q1–Q21), reconciliation checks, and 15 business problem solutions
- `rides_capstone_powerbi_dashboard.pdf` — 3-page interactive dashboard export (KPIs, Operations, Retention & Promos)

## Headline Metrics (Reconciled Across Excel, SQL & Power BI)
- **Total Rides:** 5,200 | **Completed Rides:** 4,690 (90.19%)
- **Total Completed Fare Revenue:** ₹92.15M
- **Average Fare:** ₹19.65K | **Average Tip %:** 2.95%
- **Unresolved Support Tickets:** 57 of 240 (23.8%)
- **Payment Failure Rate:** 4.14% (Wallet highest at 4.76%)

## Key Business Insights & Recommendations
1. **Top Market:** Delhi delivers the highest revenue per user (₹44,094) with a low complaint rate (4.19 tickets / 100 rides)—prioritize acquisition here and in Bangalore.
2. **Promotions & Referrals:** Broad promo rides have lower repeat frequency (1.42 vs. 1.78 rides/user) and ~5.6% lower average fare. Non-referral users slightly outperform referrals on activity and revenue/user (₹113.7K vs. ₹110.3K). Tie incentives to post-onboarding milestones instead of blanket discounts.
3. **Support Bottlenecks:** *Overcharging* has the highest escalation rate (11.4%) and longest resolution time (106 days avg), while *Other* drives the largest unresolved backlog (31.3%).
4. **Urban Congestion:** All slowest short-distance routes (≤ 50 km) are same-city trips (3.55–3.80 min/km), led by Bangalore, Pune, and Delhi.

## Data-Quality Limitations Noted
- **Duplicate `UserID`s:** 602 unique IDs across 1,200 user rows (deduplicated into `users_dim` to prevent fan-out joins).
- **Incomplete Payments:** Only 1,808 of 5,200 rides (34.8%) have payment records; 3,048 completed rides have none.
- **Swapped Dates:** 2,087 `RideDate` rows had day/month swapped and were cleaned prior to analysis.
- **Synthetic Data Artifacts:** Fares appear capped at ₹50,000, tips are non-zero random amounts up to ₹100, and `Drivers.TotalRides` (817,748) does not reconcile with the 5,200 ride log.
