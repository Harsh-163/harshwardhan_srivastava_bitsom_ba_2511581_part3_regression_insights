# Final Recommendation — Part 3  (Task 9)

## 1. Which factors are most strongly associated with monthly sales?
The strongest significant drivers are **footfall**, **marketing_spend**, **inventory_availability_pct** and **customer_rating** (p<0.05 in the multiple model). Footfall alone explains 73.6% of sales variation.

## 2. Which variables should leadership focus on?
- **Footfall** — the dominant lever; traffic-driving investments have the largest associated sales impact.
- **Inventory availability** — higher availability is associated with higher sales (avoid stockouts).
- **Marketing spend** — positive and significant, but a smaller per-unit effect than footfall.

## 3. Which variables should NOT be over-interpreted?
avg_discount_pct, store_type_Mall, region_North showed weak/insignificant effects (high p-values) and should not drive decisions alone.

## 4. Recommended business action
Prioritise footfall-generating initiatives and inventory availability; treat marketing spend as a supporting lever; review under-performing store types/regions identified by the dummy coefficients and residuals.

## 5. Risks and limitations
- The model explains 83.2% of variance — real unmodeled factors remain.
- Missing values were median-imputed (competitor_distance_km, customer_rating).
- Coefficients are associational, estimated on this sample.

## 6. Why association is not causation
Regression measures how variables move together, not that one causes another. Footfall and sales may both be driven by location quality or seasonality. A controlled experiment is needed to confirm causal impact before large reallocations.
