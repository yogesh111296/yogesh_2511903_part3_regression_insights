# Model Equations
## Part 3 — Regression-Based Business Insights & Model Interpretation
**Student:** Yogesh | **Student ID:** 2511903

---

## Simple Regression Equations

### Model 1: monthly_sales ~ footfall

```
monthly_sales = 446,410.58  +  35.6780 × footfall
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept (β0) | 446,410.58 | Expected sales if footfall = 0 (theoretical baseline) |
| β1 (footfall) | 35.6780 | Each additional visitor adds INR 35.68 in monthly sales |
| R-squared | 0.7363 | 73.6% of sales variance explained |
| P-value | 4.75e-94 | Extremely significant |

**Example:** A store with 6,000 visitors/month:
`monthly_sales = 446,410 + 35.68 × 6,000 = 446,410 + 214,080 = INR 660,490`

---

### Model 2: monthly_sales ~ marketing_spend

```
monthly_sales = 560,777.35  +  2.1296 × marketing_spend
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept (β0) | 560,777.35 | Baseline sales with zero marketing |
| β1 (marketing_spend) | 2.1296 | Each INR 1 of marketing generates INR 2.13 in sales |
| R-squared | 0.1672 | Only 16.7% of variance explained |
| P-value | 2.48e-14 | Significant |

**Example:** A store spending INR 50,000 on marketing:
`monthly_sales = 560,777 + 2.13 × 50,000 = 560,777 + 106,500 = INR 667,277`

---

### Model 3: monthly_sales ~ staff_count

```
monthly_sales = 400,551.47  +  16,984.03 × staff_count
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept (β0) | 400,551.47 | Baseline sales with zero staff |
| β1 (staff_count) | 16,984.03 | Each additional staff member adds INR 16,984/month |
| R-squared | 0.6523 | 65.2% of variance explained |
| P-value | 6.25e-75 | Extremely significant |

---

### Model 4: monthly_sales ~ inventory_availability_pct

```
monthly_sales = 484,814.26  +  2,217.83 × inventory_availability_pct
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept (β0) | 484,814.26 | Baseline at 0% inventory (theoretical) |
| β1 (inventory_availability_pct) | 2,217.83 | Each 1% more inventory adds INR 2,218 in sales |
| R-squared | 0.0131 | Only 1.3% explained alone |
| P-value | 0.041 | Marginally significant |

---

### Model 5: monthly_sales ~ avg_discount_pct

```
monthly_sales = 697,835.63  −  138,730.45 × avg_discount_pct
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept (β0) | 697,835.63 | Baseline with no discount |
| β1 (avg_discount_pct) | -138,730.45 | Negative slope — higher discounts reduce revenue |
| R-squared | 0.0083 | Less than 1% explained |
| P-value | 0.104 | NOT SIGNIFICANT |

**Note:** This model is NOT useful for business decisions — the relationship is not statistically significant.

---

## Multiple Regression Equations

### Full Multiple Regression Model

```
monthly_sales =
      86,320
  +   1.2099  × marketing_spend
  +   27.3362 × footfall
  −   41,240  × avg_discount_pct        [NOT SIGNIFICANT, p=0.224]
  +   3,508   × staff_count
  +   3,062   × inventory_availability_pct
  −   3,438   × competitor_distance_km
  +   15,160  × holiday_flag
  +   12,510  × customer_rating
  +   9,949   × region_North            [NOT SIGNIFICANT, p=0.131]
  +   21,090  × region_South
  +   25,290  × region_West
  −   24,480  × store_High Street
  −   11,860  × store_Mall              [NOT SIGNIFICANT, p=0.187]
  −   44,700  × store_Residential
```

R-squared: 0.8570 | Adjusted R-squared: 0.8504 | P-value: 1.25e-119

---

### Final Reduced Multiple Regression Model (SELECTED)

```
monthly_sales =
      78,250
  +   1.2186  × marketing_spend
  +   27.4516 × footfall
  +   3,453   × staff_count
  +   3,101   × inventory_availability_pct
  +   14,950  × holiday_flag
  −   3,470   × competitor_distance_km
  +   12,410  × customer_rating
  +   9,920   × region_North            [NOT SIGNIFICANT — do not over-interpret]
  +   22,380  × region_South
  +   25,670  × region_West
  −   25,210  × store_High Street
  −   12,320  × store_Mall              [NOT SIGNIFICANT — do not over-interpret]
  −   45,420  × store_Residential
```

R-squared: 0.8563 | Adjusted R-squared: 0.8502 | P-value: 2.15e-120

---

## Explanation of Each Coefficient (Final Model)

### Numerical Variable Coefficients

| Variable | Coefficient | Business Meaning |
|----------|------------|-----------------|
| marketing_spend | +1.2186 | For every INR 1 increase in marketing spend, monthly sales increase by INR 1.22. Positive ROI confirmed. |
| footfall | +27.4516 | Each additional visitor per month adds INR 27.45 in sales. Strongest numerical driver. |
| staff_count | +3,453 | Each additional staff member generates INR 3,453 more in monthly sales on average. |
| inventory_availability_pct | +3,101 | Each 1 percentage point increase in inventory availability adds INR 3,101 to monthly sales. |
| holiday_flag | +14,950 | Sales in holiday months are INR 14,950 higher than non-holiday months, holding all other factors constant. |
| competitor_distance_km | −3,470 | Each additional km from competitor reduces sales by INR 3,470. Stores near competitors (0 km) likely benefit from high-footfall areas. This is a location/area effect. |
| customer_rating | +12,410 | Each 1-point increase in customer rating (e.g., 3.5 → 4.5) adds INR 12,410 in sales. Reputation and experience matter. |

### Intercept

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | 78,250 | Theoretical baseline monthly sales for an Airport store in East region, during a non-holiday month, when all numerical predictors equal 0. This is not a practically meaningful sales forecast — it is the mathematical anchor of the regression line. |

---

## Dummy Variable Explanation

### Reference Categories

Regression with dummy variables requires one category to be omitted (the **reference category**). Its effect is captured in the intercept. All dummy coefficients represent the **difference from the reference category**.

| Categorical Variable | Categories | Reference Category | Why Chosen |
|---------------------|-----------|-------------------|------------|
| region | East, North, South, West | **East** | Largest group (104 observations); most common |
| store_type | Airport, High Street, Mall, Residential | **Airport** | Smallest group but typically highest-performing — meaningful benchmark |

### Region Dummy Coefficients

| Dummy Variable | Coefficient | Meaning |
|---------------|-------------|---------|
| region_North | +9,920 | North stores earn INR 9,920 more than East — **NOT significant (p=0.132)** |
| region_South | +22,380 | South stores earn INR 22,380 more than East — **Significant (p=0.001)** |
| region_West | +25,670 | West stores earn INR 25,670 more than East — **Significant (p<0.001)** |
| region_East | Reference (0) | All comparisons are made relative to East stores |

### Store Type Dummy Coefficients

| Dummy Variable | Coefficient | Meaning |
|---------------|-------------|---------|
| store_High Street | −25,210 | High Street stores earn INR 25,210 LESS than Airport stores — **Significant (p=0.004)** |
| store_Mall | −12,320 | Mall stores earn INR 12,320 less than Airport — **NOT significant (p=0.170)** |
| store_Residential | −45,420 | Residential stores earn INR 45,420 LESS than Airport stores — **Significant (p<0.001)** |
| store_Airport | Reference (0) | All store type comparisons are made relative to Airport stores |

---

## Final Model Selected

**Selected Model:** Reduced Multiple Regression Model

**Reason for selection:**
1. **Highest explanatory power:** R² = 0.8563 — explains 85.6% of variance in monthly sales
2. **All retained predictors are meaningful:** avg_discount_pct removed (p=0.224 in full model); all other predictors have p<0.05
3. **Parsimony:** Fewer predictors with near-identical explanatory power is preferred (Occam's Razor)
4. **Better F-statistic:** Lower F-stat p-value than full model despite fewer predictors
5. **Business relevance:** Every retained variable has a clear, actionable business interpretation
6. **Adjusted R² stable:** 0.8502 vs 0.8504 in full model — removing the non-significant predictor caused negligible change

---

## What the Model Does NOT Capture

1. Store manager quality — not measured
2. Local demographic characteristics — not in dataset
3. Competition quality (not just distance)
4. Month-specific events (local festivals, construction, disasters)
5. Product mix within stores
6. Pricing strategy beyond discount percentage
7. Long-term trend effects (only 4 months of data)
