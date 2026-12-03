# 🚗 Automotive Financing & Promo Performance Analytics Pipeline

![Project Banner](assets/thumb_automotive_financing.jpg)

## 📌 Executive Summary
An end-to-end **Business Data Analytics** case study evaluating **2,515 raw automotive financing applications** (Jan–Nov 2026) across **12 branches**, **24 dealers**, and **6 promotional schemes**. The project integrates **Excel Power Query** for data governance, **SQLite** for relational modeling and feature engineering, and **Excel + VBA** for a 3-page executive monitoring dashboard.

> **Disclaimer:** *This repository uses a synthetic, industry-simulated dataset modeled after real-world automotive multifinance operations for portfolio demonstration purposes.*

---

## 🎯 Business Objectives
1. **Disbursement & Margin Performance:** Evaluate loan approval conversion and net financing profitability after promo subsidies.
2. **Promo Subsidy Efficiency:** Compare conversion rates against early default risk across 6 promotional schemes.
3. **Credit Risk & Underwriting Audit:** Identify high-risk borrower segments across Debt-to-Income (DTI) tiers and loan tenors.
4. **Operational SLA Bottlenecks:** Measure branch Turnaround Time (TAT), surveyor workload, and customer cancellation rates.

---

## 📊 Key Performance Indicators (KPI Overview)

| Metric | Actual Result | Target / Benchmark | Business Interpretation |
| :--- | :---: | :---: | :--- |
| **Clean Loan Pipeline** | **2,492 Apps** | — | Consolidated from 2,515 raw records after deduplication & age outlier filtering |
| **Approval & Disbursement Rate** | **42.6%** (1,062 contracts) | ≥ 40.0% | Outperformed national conversion benchmark by +2.6 percentage points |
| **Total Disbursement Volume** | **IDR 230.20 B** | IDR 225.00 B | +IDR 5.20 B surplus, driven by Jabodetabek and Bandung branches |
| **Net Financing Margin** | **IDR 52.68 B** | Net Profitability | Cumulative flat interest & admin/insurance fees net of promo subsidies |
| **Early Delinquency Rate (DPD >30)** | **7.34%** | Max. 6.00% | Exceeded risk threshold (+1.34%), triggered by 10% Low-DP promo defaults |

---

## 🛠️ End-to-End Technical Architecture

### Stage 1: Data Governance & Preparation (`Excel Power Query`)
Audited and standardized three internal tables (`Loan Applications`, `Promo Master`, and `Branch & Dealer Master`) prior to relational loading:
* **Deduplication:** Removed 15 duplicate `App_ID` records to prevent double-counting disbursement volume.
* **Key Standardization:** Applied `Trim`, `UPPERCASE`, and `Replace Values` across 60 inconsistent promo codes (`promo_dp10`, `PROMO-DP10`) achieving 100% referential integrity (`0 unmapped`).
* **Date & Demographic Normalization:** Standardized 40 mixed local (`DD/MM/YYYY`) and ISO (`YYYY-MM-DD`) dates, mapped `L/P` gender codes, and trimmed whitespace across debtor names.
* **Missing Value Imputation:** Imputed 35 null `Occupation` entries as `"Unknown"` and 25 null `Monthly_Income_IDR` records using median income to prevent zero-division errors in DTI ratios.
* **Policy Filtering:** Filtered 8 out-of-policy age outliers (16–17 and 98–99 years old) to retain 2,492 compliant records (ages 21–65).

### Stage 2: Relational Data Modeling & Feature Engineering (`SQLite`)
Loaded normalized CSV exports (`fact_loan_clean.csv`, `dim_promo_clean.csv`, `dim_branch_dealer_clean.csv`) into SQLite:
* **Relational Integrity Audit:** Verified unique record counts and zero orphan keys via `LEFT JOIN` and conditional `CASE WHEN IS NULL` checks.
* **Promo & Risk Aggregation:** Used Common Table Expressions (`WITH loan_metrics`) and `CAST(... AS REAL)` to calculate net principal, promo subsidy cost, net margin, and `Early DPD >30` rates per promo scheme.
* **Branch SLA & Workload Analysis:** Computed branch Turnaround Time via `JULIANDAY(decision_date) - JULIANDAY(app_date)`, applications per surveyor, and customer cancellation rates.
* **Master Analytical View:** Created `vw_mtf_master_analytics` (2,492 rows × 49 columns) combining all 3 tables with 9 derived KPIs (`DTI_Ratio`, `SLA_Status`, `Net_Margin`) as the single source of truth for Excel.

### Stage 3: 3-Page Executive Dashboard (`Microsoft Excel & VBA`)
1. **Page 1 — Executive Portfolio & Disbursement Overview:** National KPI cards, monthly disbursement trends (peaking in July at IDR 27.35 B), branch rankings, and sales channel breakdown.
2. **Page 2 — Promo Program & Product Scorecard:** Side-by-side comparison of approval rate, average DP, disbursement, net margin, and Early DPD >30 days across all 6 promos and 4 vehicle categories.
3. **Page 3 — Credit Risk & Operational SLA Funnel:** DTI × Tenor early delinquency risk heatmap, application funnel breakdown, and branch Turnaround Time audit.

---

## 💡 Key Insights & Actionable Recommendations

1. **Mitigate High Default Risk on Low-DP Promos (`PROMO_DP10`):**
   * *Finding:* Generated the highest disbursement (IDR 83.49 B | 49.4% approval), but recorded **14.53% Early DPD >30 days**—nearly 3× higher than regular financing (5.12%).
   * *Action:* Cap maximum loan tenor at **48 months** (or require ≥15% DP) for self-employed applicants with `DTI > 45%`.
2. **Scale High-Margin Digital Acquisitions:**
   * *Finding:* Digital app campaigns (`Cashback Digital` & `Free Admin`) delivered strong combined net margins (IDR 13.38 B) with minimal early delinquency (**1.80% – 4.23%**).
   * *Action:* Reallocate **20% of subsidy budget** from `PROMO_DP10` toward digital promo bundling on the mobile app channel.
3. **Resolve Branch Survey Bottlenecks (Medan Branch):**
   * *Finding:* Medan averaged **32.9 applications/surveyor**, stretching Turnaround Time to **7.09 days** (vs. 2-day SLA target) and driving a **15.7% customer cancellation rate**.
   * *Action:* Introduce **Desk-Verification** (waiving physical field surveys) for pre-screened bank referral customers with clean credit history (`SLIK Kol 1`) and `DP ≥ 25%`.

---

## 📂 Repository Contents
* [`data/clean/`](data/clean/) — Cleaned relational CSV tables ready for SQLite/SQL import.
* [`sql/`](sql/) — Modular SQLite scripts for integrity auditing, promo evaluation, SLA analysis, and master view creation.
* [`dashboard/`](dashboard/) — Macro-enabled Excel workbook (`.xlsm`) containing the 3-page interactive executive dashboard.
* [`presentation/`](presentation/) — Full 7-slide executive case study deck (`PDF`).
