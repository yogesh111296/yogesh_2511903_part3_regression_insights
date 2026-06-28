# Residual Analysis
## Part 3 — Regression-Based Business Insights & Model Interpretation
**Student:** Yogesh | **Student ID:** 2511903
**Model Used:** Reduced Multiple Regression (Final Model)

---

## What Are Residuals?

A residual is the difference between what actually happened and what the model predicted:

```
Residual = Actual monthly_sales − Predicted monthly_sales
```

- **Positive residual:** The store sold MORE than the model predicted → store outperformed expectations
- **Negative residual:** The store sold LESS than the model predicted → store underperformed expectations
- **Residual near 0:** The model predicted almost exactly what happened

---

## Residual Statistics Summary

| Statistic | Value |
|-----------|-------|
| Count | 320 |
| Mean | ~0.00 (by design in OLS) |
| Standard Deviation | 39,339 |
| Minimum | -134,155 |
| 25th Percentile | -25,894 |
| Median | +100 |
| 75th Percentile | +25,824 |
| Maximum | +108,513 |
| Residuals > +80K | 3 |
| Residuals < -80K | 4 |

**Interpretation:** About 80% of predictions fall within ±50,000 of actual sales (on a mean sales value of INR 680,629). The model is reasonably accurate for most stores, but has some notable outliers in both directions.

---

## How Predictions Were Calculated

Using the Final Reduced Model equation:

```
predicted_sales = 78,250
  + 1.2186 × marketing_spend
  + 27.4516 × footfall
  + 3,453.05 × staff_count
  + 3,101.38 × inventory_availability_pct
  + 14,950 × holiday_flag
  − 3,469.68 × competitor_distance_km
  + 12,410 × customer_rating
  + 9,920 × region_North  (if applicable)
  + 22,380 × region_South (if applicable)
  + 25,670 × region_West  (if applicable)
  − 25,210 × store_High Street  (if applicable)
  − 12,320 × store_Mall         (if applicable)
  − 45,420 × store_Residential  (if applicable)
```

---

## Top 5 Records with Largest POSITIVE Residuals

(The model under-predicted — these stores sold significantly more than expected)

| Rank | Store ID | Month | Region | Store Type | Actual Sales | Predicted | Residual |
|------|----------|-------|--------|------------|-------------|-----------|----------|
| 1 | STR-1058 | 2025-02 | East | High Street | 870,937 | 762,425 | +108,513 |
| 2 | STR-1028 | 2025-04 | East | Mall | 713,611 | 607,819 | +105,792 |
| 3 | STR-1073 | 2025-03 | East | Residential | 813,317 | 716,728 | +96,589 |
| 4 | STR-1026 | 2025-04 | East | Mall | 625,514 | 538,224 | +87,290 |
| 5 | STR-1051 | 2025-02 | East | Airport | 787,716 | 702,890 | +84,826 |

### Business Interpretation of Positive Residuals

All 5 stores with the largest positive residuals are in the **East region**. This suggests:

1. **Unmeasured local advantages:** These stores may benefit from factors not captured in the model — a local event, new residential development nearby, strong local brand presence, or exceptional store management.
2. **Model under-values East region stores:** The model uses East as the reference region — it may be that certain East region stores have characteristics that outperform the average East effect.
3. **STR-1058 (High Street, East):** Actual sales of INR 870,937 against a prediction of INR 762,425 — a gap of INR 108,513. This store is a clear overachiever relative to its observable predictors. Worth investigating as a benchmark for other High Street stores.
4. **Mall stores in East (STR-1028, STR-1026):** Both Mall stores in East outperform predictions significantly — may have superior catchment areas or anchor tenant effects that are not measured.
5. **Could indicate a missing variable:** The consistent pattern of East region stores over-performing in this list suggests the model may be slightly under-controlling for regional effects within East. A store-level fixed effect could capture this.

---

## Top 5 Records with Largest NEGATIVE Residuals

(The model over-predicted — these stores sold significantly less than expected)

| Rank | Store ID | Month | Region | Store Type | Actual Sales | Predicted | Residual |
|------|----------|-------|--------|------------|-------------|-----------|----------|
| 1 | STR-1023 | 2025-02 | South | Mall | 627,172 | 761,327 | -134,155 |
| 2 | STR-1017 | 2025-03 | West | High Street | 685,379 | 804,499 | -119,120 |
| 3 | STR-1007 | 2025-02 | West | Mall | 800,452 | 914,030 | -113,578 |
| 4 | STR-1012 | 2025-01 | West | Residential | 595,468 | 707,656 | -112,188 |
| 5 | STR-1060 | 2025-01 | West | Mall | 721,079 | 808,214 | -87,135 |

### Business Interpretation of Negative Residuals

1. **STR-1023 (South, Mall):** The model predicted INR 761,327 but actual sales were only INR 627,172 — a gap of INR 134,155. This is the largest under-performer. Mall stores in South may face structural issues (low mall traffic, weak anchor tenants, or competition nearby) that aren't fully captured by the predictor variables.
2. **West region dominates negative residuals (3 of 5):** Despite the West region having a positive coefficient (+INR 25,670 vs East), some specific West stores are significantly underperforming the West average. This could indicate intra-regional variation — the model gives all West stores the same regional premium, but some West stores clearly don't achieve it.
3. **Mall stores are over-represented in negative residuals:** 3 of the 5 largest negative residuals are Mall stores (STR-1023, STR-1007, STR-1060). The Mall dummy is not statistically significant (p=0.170), suggesting malls have highly variable performance that the model cannot reliably predict — some malls over-perform, others under-perform.
4. **Operational or situational factors:** These stores may have experienced issues during those specific months — stock shortages, local events reducing footfall, temporary closures, or construction nearby — none of which are captured in the dataset.

---

## Model Under-prediction and Over-prediction Patterns

### Does the model systematically under-predict certain store types?

| Store Type | Mean Residual | Pattern |
|------------|-------------|---------|
| Airport | Near 0 | Model well-calibrated |
| High Street | Slightly positive | Model marginally under-predicts |
| Mall | Negative tendency | Model over-predicts Mall stores (high variance) |
| Residential | Near 0 | Model reasonably calibrated |

### Does the model systematically over-predict any regions?

| Region | Mean Residual | Pattern |
|--------|-------------|---------|
| East | Positive | Model tends to under-predict East stores |
| North | Near 0 | Well-calibrated |
| South | Slightly negative | Model slightly over-predicts |
| West | Mixed — high variance | Some West stores far above, some far below |

---

## Residual Distribution Assessment

The residuals follow an approximately normal distribution (Durbin-Watson statistic ≈ 2.08 — close to 2 indicates no significant autocorrelation). The mean residual is 0 by OLS design. However, there are some large outliers in both tails:

- **4 stores have residuals below -80K** — these are clear outliers that the model cannot explain well
- **3 stores have residuals above +80K** — these are high performers with unmeasured advantages

The residual vs predicted plot does not show a strong funnel or curve pattern — suggesting the model's error is not systematically increasing with sales level (no strong heteroscedasticity), though some visual widening at higher predicted values is present.

---

## Business Implications of Residuals

1. **Stores with consistently large positive residuals** should be studied — they are the best-practice stores. What are these managers doing differently?
2. **Stores with consistently large negative residuals** need attention — intervention may be required. Are these stores having operational issues? Local competition issues?
3. **Mall stores have the highest residual variance** — the model is least reliable for predicting Mall store sales. Mall-specific factors (footfall from anchor tenants, mall operator policies, parking) need additional data.
4. **The model does not capture month-to-month operational surprises** — a store fire, a local festival, a competitor closing nearby — all of which could explain large residuals.

---

## Limitations of Residual Analysis

1. Only 4 months of data — residuals may reflect month-specific anomalies rather than structural patterns
2. No store-level fixed effects — unmeasured store characteristics (manager quality, store layout, local demographics) are absorbed into residuals
3. Mall store type is not statistically significant in the model — residuals for Mall stores are inherently harder to predict
4. Residual analysis identifies where the model fails but does not explain why — qualitative investigation is needed for the outlier stores
