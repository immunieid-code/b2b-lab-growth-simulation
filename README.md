# B2B Lab Equipment — Growth & Revenue Simulation Model

Follow-on engagement for **PT Gagas Envirotek**, building on [the customer analytics project](https://github.com/immunieid-code/b2b-lab-analytics). It extends the RFM/K-Means baseline into a predictive model: who is likely to buy again, who is likely to cross-buy, and what next year's revenue looks like once those two behaviors are modeled instead of assumed.

**Tools:** Python (Pandas, Scikit-Learn, Statsmodels, Prophet)

---

## Project Overview

This was a follow-on 2026 engagement for PT Gagas Envirotek using the same 2020–2025 purchase-order history as the customer-segmentation study. It extended descriptive account tiers into cross-sell, 180-day retention and revenue-planning scenarios. The reported AUC is a holdout model result; the 2026–2027 figures are forecasts, not realized sales.

## The problem

The distributor's revenue was healthy on paper but structurally fragile: 84.8% of it came from one product type (lab instruments), sold mostly as one-time, high-value transactions rather than repeat business. Leadership could see this in hindsight from a revenue chart, but had no forward-looking answer to three questions: which of the 314 active customers is about to stop buying, which instrument buyers are realistic candidates for consumables or spare parts, and what happens to next year's target if neither is addressed.

## What I built

A five-model layer on top of the existing customer/product feature set:

- **Product type classifier** — Random Forest on quantity, PO value, brand, and market to tag every line item as instrument, spare part, or consumable, validated on accuracy, precision, and recall.
- **Cross-sell opportunity model** — Logistic Regression on a customer × product-type pivot, scoring every instrument buyer 0–1 on their likelihood of also buying consumables or spare parts. AUC 0.97 on holdout.
- **Product lifetime segmentation** — every SKU classified as Long-Life Repeat, One-Time High-Value, or Slow-Moving from the gap between its first and last sale.
- **Customer retention model** — Logistic Regression on frequency, monetary value, average order value, and product/brand breadth, predicting repeat-purchase likelihood within a 180-day window.
- **Revenue forecast ensemble** — ARIMA and Prophet run in parallel on the monthly revenue series, cross-checked against each other rather than trusted individually.
- **Full revenue simulation** — `Revenue_future = Baseline × Retention × Cross-Sell × CLTV`, run under conservative, moderate, and optimistic scenarios and checked against the distributor's annual target.

## Key results

- **314 customers, 1,575 purchase orders, Rp 32.66 billion in revenue (2020–2025)** analyzed end to end.
- **Revenue concentration confirmed the risk:** the Loyal segment (22.6% of customers) generated ~79% of revenue (Rp 25.76 billion); Risk + Churn segments (46.8% of customers) contributed under 5%.
- **Cross-sell model reached AUC 0.97**, with a holdout confusion matrix of 62 true negatives, 9 true positives, 1 false positive, and 7 false negatives — precise enough to prioritize sales calls without flooding the team with false leads.
- **Retention scoring flagged 73.6% of the customer base as high churn risk**, against only 2.2% scored high-retention, reframing "healthy revenue" into "revenue one bad quarter away from a cliff."
- **Prophet forecast:** ≈ Rp 5.57 billion for 2026, ≈ Rp 5.25 billion for 2027, used as the baseline layer of the revenue simulation rather than a standalone answer.

## Notes

The cleaned project notebooks are in [`notebooks/revenue.ipynb`](notebooks/revenue.ipynb) and [`notebooks/seasonality.ipynb`](notebooks/seasonality.ipynb). They have no executed outputs. The underlying purchase-order ledger and customer-level outputs are withheld, so the notebooks require private inputs and path changes before they can run. Model names and formulas above reflect the project; forecasts and revenue scenarios are projections, not realized revenue.
