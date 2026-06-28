# Final Business Recommendation
## Part 3 — Regression-Based Business Insights & Model Interpretation
**To:** Retail Chain Leadership Team
**From:** Yogesh (Student ID: 2511903)
**Subject:** Regression Analysis — Drivers of Monthly Store Sales Performance

---

## Executive Summary

A regression analysis of 320 store-month records across 4 regions and 4 store types identified the key factors driving monthly sales performance. The final model explains **85.6% of variation in monthly sales** (R²=0.8563), which is an excellent fit for a real business dataset.

**The three most powerful drivers of monthly sales are:**
1. **Footfall** — the number of customers visiting the store (strongest driver)
2. **Staff count** — number of staff deployed per month
3. **Inventory availability** — percentage of time products are in stock

**The biggest structural gap:** Residential stores generate INR 45,420 less per month than Airport stores — the largest store-type gap in the dataset.

---

## 1. Which Factors Are Most Strongly Associated with Monthly Sales?

### Quantified by regression coefficients (holding all other factors constant):

| Factor | Effect per Unit | Strength | Direction |
|--------|----------------|----------|-----------|
| footfall | +INR 27.45 per visitor | Very Strong | Positive |
| inventory_availability_pct | +INR 3,101 per 1% increase | Strong | Positive |
| staff_count | +INR 3,453 per additional staff | Strong | Positive |
| customer_rating | +INR 12,410 per 1-star increase | Strong | Positive |
| marketing_spend | +INR 1.22 per INR 1 spent | Moderate | Positive |
| holiday_flag | +INR 14,950 in holiday months | Moderate | Positive |
| competitor_distance_km | −INR 3,470 per km farther | Moderate | Negative (counter-intuitive) |
| store_Residential (vs Airport) | −INR 45,420 lower baseline | Strong (structural) | Negative |
| region_West (vs East) | +INR 25,670 higher baseline | Strong (structural) | Positive |
| region_South (vs East) | +INR 22,380 higher baseline | Moderate (structural) | Positive |

---

## 2. Which Variables Should Leadership Focus On?

### Priority 1 — Footfall (Highest ROI lever)
Footfall has the highest R² in simple regression (73.6%) and remains the strongest coefficient in the multiple model. **Every additional visitor generates INR 27.45 in monthly sales.** A store averaging 6,500 visitors/month that grows to 7,500 visitors would see sales increase by approximately INR 27,450/month (INR 329,400/year).

**Recommended actions:**
- Invest in footfall-driving marketing: local events, in-store activations, digital geo-targeting
- Improve store signage and visibility
- Analyse what West and South region stores do differently to drive footfall

### Priority 2 — Inventory Availability (+INR 3,101 per 1% improvement)
Each 1 percentage point increase in inventory availability is associated with INR 3,101 more in monthly sales. Stores with consistent stock availability capture demand that stock-out stores lose.

**Recommended actions:**
- Identify the 20% of SKUs causing most stock-outs and prioritise their replenishment
- Set a minimum inventory availability threshold of 92% for all stores
- Review supply chain response times for high-demand categories

### Priority 3 — Customer Rating (+INR 12,410 per 1-star increase)
Surprisingly, customer rating shows a meaningful relationship with sales even after controlling for footfall and store type. A store that improves its rating from 3.5 to 4.5 is associated with INR 12,410 more in monthly sales.

**Recommended actions:**
- Invest in staff service training, particularly for Residential and High Street stores
- Address the root causes of low ratings (long queues, product unavailability, unhelpful staff)
- Track ratings monthly alongside sales performance

### Priority 4 — Marketing Spend (+INR 1.22 return per INR 1 spent)
The model confirms marketing spend has a positive ROI (>1x return). While the coefficient is modest, it is consistent and statistically significant (p<0.001).

**Recommended actions:**
- Do not cut marketing budgets — the return is confirmed
- Test increasing marketing spend for under-performing stores with strong inventory and staff
- Measure incremental footfall as a result of marketing campaigns

### Priority 5 — Staffing (+INR 3,453 per additional staff member)
Staff count is strongly linked to sales — reflecting both service capacity and store size. Adding one staff member is associated with ~INR 3,453 more in monthly sales.

**Recommended actions:**
- Ensure Residential stores are not under-staffed relative to their catchment
- Scale staffing to match holiday periods (holiday months already add ~INR 14,950)
- Use the residual analysis to identify under-staffed high-potential stores

---

## 3. Which Variables Should NOT Be Over-Interpreted?

### avg_discount_pct — Excluded from final model (p=0.224)
Discount percentage is **not significantly associated with higher monthly sales** at the store aggregate level. This does not mean discounts never work — they may drive volume but compress revenue. The model measures revenue, not units sold.

**Caution:** Leadership should not assume that deeper discounting will reliably increase monthly sales. This analysis does not support that strategy.

### competitor_distance_km — Negative coefficient (p<0.001, but counter-intuitive)
The model shows that stores farther from competitors have *lower* sales — which seems backwards. This is likely a **confounding location effect**: stores near competitors tend to be in high-footfall commercial zones (malls, high streets, transport hubs), which already generate more traffic. Being near a competitor is a symptom of being in a high-traffic area.

**Caution:** Do not interpret this as "open stores near competitors to boost sales." The variable is really a proxy for commercial area density.

### region_North — Not statistically significant (p=0.132)
The North region coefficient of +INR 9,920 vs East is **not statistically significant**. There is not sufficient evidence in this dataset to conclude that North stores outperform East stores.

### store_Mall — Not statistically significant (p=0.170)
Mall stores show no statistically significant sales difference from Airport stores. Mall store performance is highly variable — some malls far over-perform, others under-perform (as seen in residuals). Leadership should not make blanket investments in or cuts to Mall stores based on store type alone.

---

## 4. Recommended Business Actions

### Immediate Actions (0–3 months)
| Action | Basis | Expected Impact |
|--------|-------|----------------|
| Launch footfall-driving campaigns for bottom-quartile stores | Footfall is #1 sales driver (R²=0.74 alone) | Significant revenue uplift |
| Set minimum inventory availability target at 92% for all stores | +INR 3,101 per 1% improvement | Estimated +INR 6,202/month per store from 90%→92% |
| Deploy additional staff ahead of holiday months | Holiday adds +INR 14,950/month | Maximise capacity when demand peaks |

### Medium-Term Actions (3–6 months)
| Action | Basis | Expected Impact |
|--------|-------|----------------|
| Service quality training initiative for Residential stores | Rating +1 star → +INR 12,410 | Customer experience drives repeat visits |
| Study West and South region stores' best practices | +INR 25,670 and +INR 22,380 vs East | Apply learnings to East and North stores |
| Stop using discount rate as a primary sales lever | avg_discount_pct not significant (p=0.224) | Protect margins without revenue benefit |

### Strategic Actions (6–12 months)
| Action | Basis | Expected Impact |
|--------|-------|----------------|
| Investigate the INR 45,420 gap between Residential and Airport stores | store_Residential coefficient | May require format redesign or product mix change |
| Investigate STR-1058 (East, High Street) — residual +108K | Consistently outperforms model | Best-practice identification |
| Review under-performing West region stores (3 of 5 largest negative residuals from West) | High variance in West residuals | Operational intervention needed |

---

## 5. Risks and Limitations

### What the model does NOT capture:
1. **Store manager quality** — leadership ability is not measured and likely explains some residual variance
2. **Local demographic trends** — population density, income levels, age distribution not in dataset
3. **Product mix** — what categories are sold in each store is not captured
4. **Competitor quality** — competitor distance is measured, but competitor strength is not
5. **Historical trends** — only 4 months of data limits our ability to detect seasonality or long-term shifts

### Statistical limitations:
1. **Correlation, not causation** — the model shows which factors are associated with higher sales, but does not prove that changing one factor will mechanically increase sales
2. **Multicollinearity risk** — footfall and staff_count are likely correlated (larger stores have more staff and more visitors). Coefficients should be interpreted with this in mind
3. **4 months only** — this limits external validity. A 12–24 month dataset would be far more reliable
4. **14 stores × 4 months × ~6 stores/region** — some region-store type combinations have very few observations

---

## 6. Why Regression Shows Association, Not Causation

Regression analysis is a powerful tool for identifying **which variables move together** with monthly sales. However, it cannot prove that changing one variable *causes* a change in sales. This matters because:

- **Reverse causality:** Higher-performing stores may attract more marketing spend — meaning marketing follows success, not the other way round
- **Confounding variables:** Footfall and staff count are both higher in large stores — we cannot always separate their individual effects cleanly
- **Selection effects:** Airport stores may have higher sales not because of the store type but because airports are high-footfall, high-income environments — the store type is correlated with location quality

**The right interpretation:** "Footfall is strongly positively associated with monthly sales (R²=0.74, p<0.001)" — NOT "increasing footfall will definitely increase sales by exactly INR 27.45 per visitor."

**To establish causation:** Leadership should design controlled experiments — for example, a randomised test where some stores receive an increased marketing budget and others don't — to establish true causal effects.

---

## Summary of Final Model

```
Final Model: Reduced Multiple Regression

monthly_sales = 78,250
  + 1.22  × marketing_spend
  + 27.45 × footfall
  + 3,453 × staff_count
  + 3,101 × inventory_availability_pct
  + 14,950 × holiday_flag
  − 3,470 × competitor_distance_km
  + 12,410 × customer_rating
  + [region and store type adjustments — see model_equations.md]

R-squared = 0.8563   (85.6% of sales variance explained)
Adjusted R-squared = 0.8502
F-statistic p-value = 2.15e-120  (model is highly significant overall)
```

This model provides a solid quantitative foundation for retail chain leadership to prioritise investments in footfall, inventory, staffing, and customer experience over less evidenced levers like deeper discounting.
