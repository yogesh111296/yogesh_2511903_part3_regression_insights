# Part 3: Regression-Based Business Insights & Model Interpretation

**Student:** Yogesh | **Student ID:** 2511903
**Course:** Business Analytics Capstone | **Part:** 3 of 4
**Repository Name:** yogesh_2511903_part3_regression_insights

---

## Business Problem Summary

A retail chain wants to understand what factors drive monthly sales performance across stores. Leadership is considering actions such as increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions.

**Goal:** Use regression analysis to identify which factors are most strongly associated with monthly sales, and provide a data-driven business recommendation.

---

## Dataset Description

- **File:** `data/business_regression_data.xlsx`
- **Records:** 320 (store-month observations)
- **Columns:** 14

| Column | Type | Role |
|--------|------|------|
| store_id | Text | Identifier — excluded from regression |
| month | Date | Identifier — excluded from regression |
| region | Categorical | East, North, South, West — converted to dummies |
| store_type | Categorical | Airport, High Street, Mall, Residential — converted to dummies |
| marketing_spend | Numeric | Independent variable |
| footfall | Numeric | Independent variable |
| avg_discount_pct | Numeric | Independent variable (not significant) |
| staff_count | Numeric | Independent variable |
| inventory_availability_pct | Numeric | Independent variable |
| competitor_distance_km | Numeric | Independent variable (6 missing → imputed with median) |
| holiday_flag | Binary (0/1) | Independent variable |
| customer_rating | Numeric | Independent variable (8 missing → imputed with median) |
| monthly_sales | Numeric | **DEPENDENT VARIABLE (Y)** |
| monthly_profit | Numeric | Excluded — outcome variable, not a predictor |

### Missing Values Handled
| Column | Missing | Action |
|--------|---------|--------|
| competitor_distance_km | 6 | Imputed with column median (4.56 km) |
| customer_rating | 8 | Imputed with column median (3.90) |

---

## Dependent and Independent Variables

- **Dependent Variable (Y):** `monthly_sales` — monthly revenue per store
- **Independent Variables (X):** marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, region (dummies), store_type (dummies)
- **Excluded:** monthly_profit (data leakage — it is derived from sales), store_id, month (identifiers)

---

## Regression Approach

### Step 1 — Correlation Analysis
Computed Pearson correlations of all numeric predictors with monthly_sales:
- footfall: r = +0.8581 (strongest)
- staff_count: r = +0.8076
- marketing_spend: r = +0.4090
- holiday_flag: r = +0.1953
- inventory_availability_pct: r = +0.1145
- avg_discount_pct: r = -0.0911 (weak, negative)
- customer_rating: r = -0.0264 (near zero)

### Step 2 — Simple Regression (5 models)
Ran individual simple regressions of monthly_sales against each key predictor:
- Model 1: monthly_sales ~ footfall (R²=0.7363) — strongest
- Model 2: monthly_sales ~ marketing_spend (R²=0.1672)
- Model 3: monthly_sales ~ staff_count (R²=0.6523)
- Model 4: monthly_sales ~ inventory_availability_pct (R²=0.0131)
- Model 5: monthly_sales ~ avg_discount_pct (R²=0.0083, p=0.104 — NOT significant)

### Step 3 — Multiple Regression (2 models)
- **Full model:** All 8 numeric predictors + 6 dummy variables (R²=0.8570)
- **Reduced model (FINAL):** Removed avg_discount_pct (p=0.224 in full model) — R²=0.8563

### Step 4 — Residual Analysis
- Calculated predicted values and residuals for all 320 records
- Identified top 5 positive and top 5 negative residuals
- Assessed patterns by region and store type

---

## Dummy Variable Approach

Categorical variables were converted to k-1 binary dummy variables to avoid the dummy variable trap (perfect multicollinearity).

### Region Dummies (Reference = East)
| Dummy Created | Meaning |
|--------------|---------|
| region_North | 1 if North, else 0 |
| region_South | 1 if South, else 0 |
| region_West | 1 if West, else 0 |
| ~~region_East~~ | **DROPPED — Reference category** |

### Store Type Dummies (Reference = Airport)
| Dummy Created | Meaning |
|--------------|---------|
| store_High Street | 1 if High Street, else 0 |
| store_Mall | 1 if Mall, else 0 |
| store_Residential | 1 if Residential, else 0 |
| ~~store_Airport~~ | **DROPPED — Reference category** |

All dummy variable coefficients represent the **sales difference compared to the reference category**, holding all other predictors constant.

Full explanation in: `outputs/model_equations.md`

---

## Model Comparison Summary

| Model | Type | R-squared | Adj R² | Significant? | Selected? |
|-------|------|-----------|--------|-------------|-----------|
| Model 1 — footfall | Simple | 0.7363 | — | YES | No |
| Model 2 — marketing_spend | Simple | 0.1672 | — | YES | No |
| Model 3 — staff_count | Simple | 0.6523 | — | YES | No |
| Model 4 — inventory | Simple | 0.0131 | — | YES (marginal) | No |
| Model 5 — avg_discount_pct | Simple | 0.0083 | — | **NO** | No |
| Full Multiple Model | Multiple | 0.8570 | 0.8504 | YES | No |
| **Reduced Model — FINAL** | **Multiple** | **0.8563** | **0.8502** | **YES** | **YES** |

Full comparison: `analysis/model_comparison.md`

---

## Final Model Selected

**Reduced Multiple Regression Model**

```
monthly_sales = 78,250
  + 1.2186 × marketing_spend
  + 27.4516 × footfall
  + 3,453 × staff_count
  + 3,101 × inventory_availability_pct
  + 14,950 × holiday_flag
  − 3,470 × competitor_distance_km
  + 12,410 × customer_rating
  + 9,920 × region_North       [p=0.132 — not significant]
  + 22,380 × region_South      [p=0.001 — significant]
  + 25,670 × region_West       [p<0.001 — significant]
  − 25,210 × store_High Street [p=0.004 — significant]
  − 12,320 × store_Mall        [p=0.170 — not significant]
  − 45,420 × store_Residential [p<0.001 — significant]

R² = 0.8563  |  Adj R² = 0.8502  |  F-stat p = 2.15e-120
```

**Why this model was chosen:**
- Explains 85.6% of monthly sales variance — excellent fit
- avg_discount_pct removed (p=0.224 in full model — not significant)
- All other predictors are statistically meaningful
- Adj R² nearly identical to full model — no loss in explanatory power
- More parsimonious — easier to explain and act on

---

## Business Recommendation Summary

### Top 3 levers for leadership to act on:

1. **Drive footfall** — Every additional visitor = +INR 27.45 in monthly sales. Invest in local marketing, events, and visibility improvements.

2. **Ensure inventory availability** — Each 1% increase in availability = +INR 3,101 in monthly sales. Target minimum 92% inventory availability across all stores.

3. **Improve customer ratings** — Each 1-star improvement = +INR 12,410 in monthly sales. Invest in service quality training especially for Residential stores (−INR 45,420 vs Airport).

### Do NOT prioritise:

- **Discounting as a sales driver** — avg_discount_pct is NOT statistically significant (p=0.104 simple, p=0.224 in full model). Deeper discounts do not reliably increase monthly sales.

### Regional focus:

- **West and South regions significantly outperform East** (+INR 25,670 and +INR 22,380 respectively). Leadership should study what these regions do differently and apply those practices to East and North stores.

Full recommendation with risk analysis: `outputs/final_recommendation.md`

---

## Assumptions and Limitations

1. **Correlation ≠ Causation:** The model shows associations, not causal proof. Controlled A/B experiments are needed to establish true causal effects.
2. **4 months of data only:** Seasonality and long-term trends cannot be reliably assessed. A 12–24 month dataset would increase reliability.
3. **Multicollinearity:** footfall and staff_count are correlated — their individual coefficients should be interpreted carefully in the multiple model.
4. **Missing variables:** Store manager quality, local demographics, product mix, and competitor quality are not captured — all likely influence sales.
5. **Outlier stores:** 7 stores have residuals exceeding ±80K — local factors are at play that the model cannot explain.
6. **Imputed values:** 14 records had missing competitor_distance_km or customer_rating — imputed with medians, which may slightly affect those coefficients.
7. **Mall stores:** store_Mall is not statistically significant (p=0.170) — the model cannot reliably distinguish Mall store performance from Airport stores.

---

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/simple_regression_output.png` | All 6 simple regression scatter plots with regression lines, R², and p-values |
| `screenshots/multiple_regression_output.png` | Coefficient plot with confidence intervals + full model summary table |
| `screenshots/residuals_preview.png` | 6-panel: actual vs predicted, residuals vs predicted, histogram, top outliers, residuals by region, residuals by store type |
| `screenshots/model_comparison_preview.png` | R-squared bar chart + full model comparison table |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx      ← Original dataset (unchanged)
├── analysis/
│   ├── regression_workbook.xlsx           ← 8-sheet workbook (dataset, clean,
│   │                                          dummies, simple regs, full model,
│   │                                          reduced model, residuals, comparison)
│   ├── model_comparison.md                ← Detailed comparison of all 7 models
│   └── residual_analysis.md               ← Top 5 positive/negative residuals
│                                              with business interpretation
├── outputs/
│   ├── regression_summary.xlsx            ← 3-sheet clean summary for evaluator
│   ├── final_recommendation.md            ← Full executive recommendation
│   └── model_equations.md                 ← All equations, dummy explanations,
│                                              coefficient interpretations
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md                              ← This file
```

---

## Tools Used

- **Python 3** — pandas, numpy, scipy, statsmodels (OLS regression), matplotlib, openpyxl
- **Excel / LibreOffice** — for manual review and verification of outputs
- **Git / GitHub** — version control and submission
