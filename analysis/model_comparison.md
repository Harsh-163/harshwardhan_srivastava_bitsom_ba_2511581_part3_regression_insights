# Model Comparison — Part 3  (Task 6)

| Model | Variables | R2 | Adj R2 | RMSE | Significant variables (p<0.05) |
|---|---|---|---|---|---|
| Simple A | sales ~ footfall | 0.7363 | 0.7355 | 53,206.68 | footfall |
| Simple B | sales ~ marketing_spend | 0.1672 | 0.1646 | 94,549.18 | marketing_spend |
| Simple C | sales ~ avg_discount_pct | 0.0083 | 0.0052 | 103,178.99 | none |
| Multiple | 11 predictors + dummies | 0.8321 | 0.8261 | 42,459.92 | footfall, marketing_spend, customer_rating, inventory_availability_pct, store_type_High Street, store_type_Residential, region_South, region_West |

## Explanatory Power
The multiple model raises R2 from 0.7363 (best simple) to 0.8321 (adjusted 0.8261), explaining substantially more sales variation than any single factor.

## Significant Variables
Useful predictors (p<0.05): footfall, marketing_spend, customer_rating, inventory_availability_pct, store_type_High Street, store_type_Residential, region_South, region_West. Weak/insignificant: avg_discount_pct, store_type_Mall, region_North.

## Business Usefulness
Decision-useful: it quantifies how footfall, marketing spend and inventory availability move sales, and which store types/regions structurally under- or over-perform.

## Limitations
- R2 below 1.0 means unmodeled factors remain (seasonality, local competition, promotions).
- Association is not causation.
- Imputed missing values (competitor_distance_km, customer_rating) add minor uncertainty.
