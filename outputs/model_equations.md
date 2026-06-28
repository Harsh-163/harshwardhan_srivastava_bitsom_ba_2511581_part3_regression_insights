# Model Equations — Part 3  (Task 8)

## 1. Simple Regression Equations
- monthly_sales = 446,410.58 + (35.6780) x footfall  (R2 = 0.7363)
- monthly_sales = 560,777.35 + (2.1296) x marketing_spend  (R2 = 0.1672)
- monthly_sales = 697,835.63 + (-138,730.4547) x avg_discount_pct  (R2 = 0.0083)

## 2. Multiple Regression Equation
monthly_sales = 91,793.05 + (34.00*footfall) + (1.20*marketing_spend) + (13,627.39*customer_rating) + (3,001.99*inventory_availability_pct) + (-45,708.55*avg_discount_pct) + (-23,787.69*store_type_High Street) + (-12,794.08*store_type_Mall) + (-41,880.25*store_type_Residential) + (6,184.51*region_North) + (18,685.41*region_South) + (18,110.86*region_West)

(R2 = 0.8321, adjusted R2 = 0.8261, RMSE = 42,459.92, n = 320)

## 3. Explanation of Each Coefficient
| Variable | Coefficient | p-value | Meaning |
|---|---|---|---|
| Intercept | 91,793.05 | 0.0551 | Baseline sales when predictors are 0 and categories are at reference |
| footfall | 34.00 | 0.0 | Change in monthly sales per +1 unit, holding others constant |
| marketing_spend | 1.20 | 0.0 | Change in monthly sales per +1 unit, holding others constant |
| customer_rating | 13,627.39 | 0.00461 | Change in monthly sales per +1 unit, holding others constant |
| inventory_availability_pct | 3,001.99 | 0.0 | Change in monthly sales per +1 unit, holding others constant |
| avg_discount_pct | -45,708.55 | 0.21072 | Change in monthly sales per +1 unit, holding others constant |
| store_type_High Street | -23,787.69 | 0.01082 | Change in monthly sales per +1 unit, holding others constant |
| store_type_Mall | -12,794.08 | 0.18658 | Change in monthly sales per +1 unit, holding others constant |
| store_type_Residential | -41,880.25 | 1e-05 | Change in monthly sales per +1 unit, holding others constant |
| region_North | 6,184.51 | 0.37968 | Change in monthly sales per +1 unit, holding others constant |
| region_South | 18,685.41 | 0.00931 | Change in monthly sales per +1 unit, holding others constant |
| region_West | 18,110.86 | 0.00405 | Change in monthly sales per +1 unit, holding others constant |

## 4. Explanation of Dummy Variables
store_type and region were converted to 0/1 dummies, dropping one level each to avoid perfect collinearity. A dummy coefficient is the sales difference versus the reference category, holding other variables constant.

## 5. Reference Categories
- store_type reference = **Airport**
- region reference = **East**

## 6. Final Model Selected
The multiple regression model.

## 7. Reason for Selecting the Final Model
It explains 83.2% of sales variation (adjusted R2 = 0.8261), far above any single-variable model (best simple R2 = 0.7363), while keeping interpretable, business-relevant drivers.
