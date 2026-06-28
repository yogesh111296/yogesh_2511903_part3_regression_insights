# Model Comparison
## Part 3 — Regression-Based Business Insights & Model Interpretation
**Student:** Yogesh | **Student ID:** 2511903

---

## Overview

Seven regression models were built and compared to identify the best predictor of monthly store sales for the retail chain. The table below summarises all models.

---

## Model Comparison Table

| Model | Type | Predictor(s) | R-squared | Adj R² | Overall P-value | All Vars Significant? |
|-------|------|-------------|-----------|--------|----------------|----------------------|
| Model 1 | Simple | footfall | 0.7363 | — | 4.75e-94 | Yes (single var) |
| Model 2 | Simple | marketing_spend | 0.1672 | — | 2.48e-14 | Yes (single var) |
| Model 3 | Simple | staff_count | 0.6523 | — | 6.25e-75 | Yes (single var) |
| Model 4 | Simple | inventory_availability_pct | 0.0131 | — | 0.041 | Yes (single var) |
| Model 5 | Simple | avg_discount_pct | 0.0083 | — | 0.104 | **NO — not significant** |
| Full Multiple | Multiple | All 8 numeric + 6 dummies | 0.8570 | 0.8504 | 1.25e-119 | **No — discount not sig** |
| **Reduced Model (FINAL)** | **Multiple** | **7 numeric + 6 dummies** | **0.8563** | **0.8502** | **2.15e-120** | **YES** |

---

## Model 1: monthly_sales ~ footfall

**Variables:** Dependent = monthly_sales | Independent = footfall
**R-squared:** 0.7363 — explains 73.6% of sales variance
**Coefficient (β1):** 35.68 — each additional visitor adds INR 35.68 in monthly sales
**P-value:** 4.75e-94 — highly significant
**Significant:** YES

**Business usefulness:** Footfall is by far the most powerful single predictor. A retail manager who can track and influence footfall has a strong lever on sales.
**Limitation:** Ignores all other factors — marketing, staffing, store type, region. Cannot guide multi-lever decisions.

---

## Model 2: monthly_sales ~ marketing_spend

**Variables:** Dependent = monthly_sales | Independent = marketing_spend
**R-squared:** 0.1672 — explains 16.7% of variance
**Coefficient (β1):** 2.13 — each INR 1 of marketing generates INR 2.13 in sales
**P-value:** 2.48e-14 — significant
**Significant:** YES

**Business usefulness:** Confirms marketing ROI is positive (>1x return). Useful for budget justification.
**Limitation:** Low R² means marketing alone explains only a small fraction of sales differences. Not a complete picture.

---

## Model 3: monthly_sales ~ staff_count

**Variables:** Dependent = monthly_sales | Independent = staff_count
**R-squared:** 0.6523 — explains 65.2% of variance
**Coefficient (β1):** 16,984 — each additional staff member adds INR 16,984/month
**P-value:** 6.25e-75 — highly significant
**Significant:** YES

**Business usefulness:** Staff count is a strong predictor — likely correlated with store size, which also drives footfall and capacity.
**Limitation:** Staff and footfall are likely correlated (multicollinearity expected in multiple regression).

---

## Model 4: monthly_sales ~ inventory_availability_pct

**Variables:** Dependent = monthly_sales | Independent = inventory_availability_pct
**R-squared:** 0.0131 — explains only 1.3% of variance
**Coefficient (β1):** 2,217.83 — each 1% more inventory availability adds INR 2,218 in sales
**P-value:** 0.041 — borderline significant
**Significant:** YES (marginally)

**Business usefulness:** Low R² as a standalone predictor, but the relationship is significant. Inventory becomes more important in the context of the full model.
**Limitation:** Very weak standalone model — inventory interacts with other factors.

---

## Model 5: monthly_sales ~ avg_discount_pct

**Variables:** Dependent = monthly_sales | Independent = avg_discount_pct
**R-squared:** 0.0083 — explains less than 1% of variance
**Coefficient (β1):** -138,730 — higher discounts slightly reduce sales (negative and non-significant)
**P-value:** 0.104 — NOT significant
**Significant:** NO

**Business usefulness:** Discounting is not a reliable lever for driving sales at the store level. This does not mean discounts never work — but at this store aggregate level, there is no significant pattern.
**Limitation:** Discounts may drive volume but compress revenue — this model measures revenue only, not units sold.

---

## Full Multiple Regression Model

**Variables:** marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, + 6 dummies (region, store type)
**R-squared:** 0.8570 | **Adjusted R²:** 0.8504
**P-value (overall):** 1.25e-119 — highly significant

**Not significant variables inside the model:**
- avg_discount_pct (p=0.224)
- region_North (p=0.131)
- store_Mall (p=0.187)

**Business usefulness:** Very strong model. Explains 85.7% of sales variance. However, includes avg_discount_pct which is not significant — adding noise without benefit.
**Limitation:** Inclusion of non-significant predictors slightly inflates standard errors of other coefficients.

---

## Reduced (Final) Multiple Regression Model — SELECTED

**Variables:** marketing_spend, footfall, staff_count, inventory_availability_pct, holiday_flag, competitor_distance_km, customer_rating, + 6 dummies (region, store type)
**R-squared:** 0.8563 | **Adjusted R²:** 0.8502
**P-value (overall):** 2.15e-120

**Why this model was selected:**
1. R² is almost identical to the full model (0.8563 vs 0.8570) — no meaningful loss in explanatory power
2. avg_discount_pct removed — was not statistically significant (p=0.224) — adds noise without value
3. All remaining numeric predictors are significant (p<0.05)
4. Adjusted R² is marginally better than dropping a non-contributing variable
5. F-statistic p-value is even lower — model is more efficient

**Business usefulness:** This is the best model for decision-making. It identifies 7 numeric business levers and 6 structural factors (region, store type) that leadership can act on.
**Limitation:** North region and Mall store type are not significantly different from the reference categories — those coefficients should not be over-interpreted.

---

## R-squared Interpretation Summary

| R² Value | Model | Interpretation |
|----------|-------|----------------|
| 0.8563 | Reduced Multiple (FINAL) | Excellent — explains 85.6% of sales variance |
| 0.8570 | Full Multiple | Excellent — but includes non-significant predictor |
| 0.7363 | Simple (footfall) | Strong — best single predictor |
| 0.6523 | Simple (staff_count) | Strong — good single predictor |
| 0.1672 | Simple (marketing_spend) | Moderate — confirms ROI but limited |
| 0.0131 | Simple (inventory) | Weak alone — more important in multiple model |
| 0.0083 | Simple (discount) | Negligible — not a useful predictor |

---

## Significant Variables Summary (Final Model)

| Variable | P-value | Significant? | Direction |
|----------|---------|-------------|-----------|
| footfall | <0.001 | YES | Positive |
| marketing_spend | <0.001 | YES | Positive |
| inventory_availability_pct | <0.001 | YES | Positive |
| competitor_distance_km | <0.001 | YES | Negative |
| customer_rating | 0.006 | YES | Positive |
| staff_count | 0.003 | YES | Positive |
| holiday_flag | 0.015 | YES | Positive |
| region_South | 0.001 | YES | Positive vs East |
| region_West | <0.001 | YES | Positive vs East |
| store_High Street | 0.004 | YES | Negative vs Airport |
| store_Residential | <0.001 | YES | Negative vs Airport |
| region_North | 0.132 | **NO** | — |
| store_Mall | 0.170 | **NO** | — |
