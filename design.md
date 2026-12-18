# HarvestIQ Phase 1 — Design Document

**Status:** Submitted for Client Approval  
**Date Sent:** 18 Dec 2026  
**Note:** Build work past the first data slice is paused until written client approval is received.

## Data flow
* **Input files:** Twelve monthly cooperative purchase and export registers (from Client documents) and daily Raver APMC market prices sourced from Agmarknet.
* **Cleaning steps:** Standardize date formats, infer and normalize unlabeled rates into a uniform per-kg metric (distinguishing per kg, 13 kg carton, and 100 kg quintal values), handle missing values, and join daily Raver APMC and Local B benchmark prices.
* **Output tables:** Cleaned Parquet/DuckDB staging tables (`stg_registers`, `stg_apmc_prices`) and analytics-ready fact/dimension tables (`fact_procurement_exports`, `dim_date`, `mart_export_profitability`).

## Tables Overview
1. **`stg_registers`**: Raw monthly register records standardized to per-kg rates and normalized volumes.
2. **`stg_apmc_prices`**: Daily Raver APMC modal/benchmark prices and Local B market prices.
3. **`fact_procurement_exports`**: Transaction-level table joining cooperative purchases, pack house rejections, and daily APMC benchmarks.
4. **`mart_export_profitability`**: Aggregated monthly summary comparing export margins vs. domestic sales to guide next year's expansion decision.

## Key Measures & Business Rules
* **Normalized Unit Rate (Rs/kg):** Rates converted to a base per-kg unit (dividing carton rates by 13 and quintal rates by 100 based on value thresholds).
* **Pack House Rejection Recovery:** `Rejected Quantity (kg) × (Daily Local B Price - Rs 3/kg pack house cost)`.
* **Procurement Price Variance:** `Cooperative Purchase Rate (Rs/kg) - Raver APMC Daily Price (Rs/kg)`.
* **Net Export Margin:** Total export revenue minus procurement cost, pack house handling (`Rs 3/kg`), and rejection losses.

## Validation Checks (Pandera)
* **Schema & Null Checks:** Ensure zero nulls in transaction dates, quantities, and normalized per-kg rates.
* **Unit Range Checks:** Confirm normalized per-kg banana prices fall within realistic bounds after dividing by 1, 13, or 100.
* **Referential Integrity:** Verify every transaction date matches a valid daily benchmark in the Raver APMC price table.
* **Non-Negative Quantities:** Ensure purchased, exported, and rejected weights are `>= 0` and `Exported + Rejected <= Total Procured`.
Once you commit the file and create the pull request, let me know if you need help updating your dashboard task card or sending your Week 1 mentor update!
వ్యక్తిగతీకరణ ఫలితాలు లేకుండా ట్రై చేయండి
