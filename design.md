# HarvestIQ Phase 1 — Design Document

**Status:** Revised for Client Approval  
**Date Sent:** 18 Dec 2026  
**Note:** Build work past the first data slice is paused until written client approval is received.

## Data flow
* **Input files:** Twelve monthly cooperative purchase and export registers (from Client documents) and daily market benchmark prices for Raver APMC and Jalgaon APMC sourced from Agmarknet.
* **Cleaning steps:** Standardize date formats, normalize unlabeled purchase/sale rates into Rs/kg (distinguishing per kg, 13 kg carton, and 100 kg quintal values), convert rejection figures into kg first (treating values up to 20 as percentage of procured lot weight and values above 20 as direct kg), log all row reconciliations, and join daily Raver APMC (with Jalgaon fallback) and local sale prices.
* **Output tables:** Cleaned Parquet/DuckDB staging tables (`stg_registers`, `stg_apmc_prices`), audit log (`audit_row_reconciliation`), and analytics-ready fact/mart tables (`fact_procurement_exports`, `mart_export_profitability`).

## Tables Overview & Row Accounting
1. **`stg_registers`**: Raw monthly register records standardized to per-kg rates and normalized kg quantities. Every source row is preserved with a unique `row_id` and status flag (no rows silently dropped).
2. **`stg_apmc_prices`**: Daily Raver APMC modal and maximum prices, supplemented with Jalgaon APMC prices strictly on dates where Raver has no trading data.
3. **`fact_procurement_exports`**: Transaction-level table joining cooperative purchases, converted rejection kg, daily purchase reference prices, and Raver maximum export benchmarks.
4. **`mart_export_profitability`**: Aggregated monthly summary evaluating export performance against Raver maximum benchmarks and net rejection realization to guide next year's expansion decision.
5. **`audit_row_reconciliation`**: Tracks total input rows vs. valid, flagged, and adjusted rows per monthly register so 100% of records are accounted for.

## Key Measures & Business Rules
* **Normalized Unit Rate (Rs/kg):** Unlabeled rates converted to a uniform per-kg unit (dividing 13 kg carton rates by 13 and 100 kg quintal rates by 100 based on value thresholds).
* **Rejection Quantity Conversion (Applied First):** Unlabeled rejection values up to 20 are interpreted as per cent and converted via `(Rejection Value / 100) × Total Procured Weight (kg)`; values above 20 are treated directly as `Rejection Value (kg)`. This conversion is strictly executed before any rejection value is calculated.
* **Purchase Reference Price:** Purchases are benchmarked against the **Raver APMC** daily modal price; **Jalgaon APMC** daily modal price is used only as a fallback on days when Raver has no data.
* **Export Sale Benchmark (Strict Separation):** Export sales are compared only with the **Raver APMC maximum price**. No measure compares export sales with the local price before the rejection step.
* **Pack House Rejection Value:** Rejected fruit is not exported, so its value is the **local sale price, less Rs 3/kg handling** (`Converted Rejected kg × (Local Sale Price - Rs 3/kg)`). The local sale price is the right price for rejected fruit because fruit failing export grading cannot be exported and is sold in the local market after incurring Rs 3/kg pack house handling.
* **Net Export Margin:** Total export revenue + net rejection realization − total procurement cost − pack house handling cost (`Rs 3/kg` on rejected fruit).

## Validation Checks (Pandera)
* **Schema & Null Checks:** Ensure zero nulls in transaction dates, lot weights, and normalized per-kg rates.
* **Unit & Rejection Threshold Checks:** Verify converted per-kg prices fall within realistic bounds and converted rejection kg (computed prior to value calculation) never exceeds total procured lot weight.
* **Market Fallback Integrity:** Verify every transaction date joins to Raver APMC first, logging an explicit `market_source = 'Jalgaon'` flag only when Raver is missing.
* **Row & Weight Reconciliation:** Confirm output row count equals input row count and `Exported kg + Rejected kg <= Total Procured kg`.

## Public Market Data Source & Risks
* **Public Data Source:** Daily Raver APMC (modal & maximum) and Jalgaon APMC benchmark prices retrieved from **Agmarknet** (Government of India).
* **Risk 1 — Ambiguous Unit/Rejection Thresholds:** Edge-case lot weights or rates near cutoff boundaries (e.g., exactly 20 for rejection % vs. kg, or carton vs. per-kg rates) could be misclassified. *Mitigation:* Flag boundary values in `audit_row_reconciliation` for manual spot-check.
* **Risk 2 — Missing APMC Data on Holidays:** Both Raver and Jalgaon markets may lack entries on non-trading days. *Mitigation:* Apply a documented nearest-prior-trading-day rule and flag imputed dates.
* **Risk 3 — Register Schema Drift Across Months:** Column names or layouts may vary across the 12 monthly files. *Mitigation:* Enforce strict schema mapping and row-count checks per file.

## Decision Log (Assumptions)
* **DL-01 (Rejection Unit Cutoff & Order):** Values up to 20 in the rejection column represent per cent (`%` of total procured weight of that lot), while values above 20 represent weight in `kg`. Conversion to `kg` is always performed before calculating any rejection value.
* **DL-02 (APMC Reference Hierarchy):** Raver APMC is the primary benchmark for purchase evaluation; Jalgaon APMC is used strictly when Raver data is absent on that date.
* **DL-03 (Export Benchmark Separation):** Export sales are compared exclusively against Raver APMC maximum price, never against local prices prior to the rejection step.
* **DL-04 (Rejection Valuation Basis):** Rejected fruit is not exported and is therefore valued at the local sale price, less Rs 3/kg pack house handling, reflecting its sale in the local market after pack house rejection.
