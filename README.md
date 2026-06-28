# Part 3 — Regression-Based Business Insights & Model Interpretation

**Analyst:** Harshwardhan Srivastava (bitsom_ba_2511581)
**Repository:** harshwardhan_srivastava_bitsom_ba_2511581_part3_regression_insights

---

## 1. Business Problem Summary

A retail chain's leadership wants to know which factors drive monthly store sales, to guide actions on marketing spend, inventory, discounting, staffing and store-type/region focus. Regression identifies the factors most strongly associated with monthly sales and supports a recommendation.

## 2. Dataset Description

`data/business_regression_data.xlsx`: 320 store-month records x 14 columns. Missing values found and imputed (median): competitor_distance_km (6, median 3.365), customer_rating (8, median 3.9).

## 3. Dependent and Independent Variables

- **Dependent:** monthly_sales
- **Numerical independents:** marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, customer_rating
- **Categorical:** region, store_type (dummies); binary: holiday_flag

---

## 4. Required Tasks — Methodology (Task 1 → Task 9)

### Task 1 — Understand the Dataset

Identified: **dependent** = monthly_sales; **independents** (numerical) = marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, customer_rating; **categorical** = region, store_type; **binary** = holiday_flag. Variables needing cleaning: competitor_distance_km, customer_rating (missing values). competitor_distance_km is retained but weakly related; IDs/month are not predictors.

### Task 2 — Prepare the Regression Workbook

`analysis/regression_workbook.xlsx` has 7 sheets: (1) Original Data, (2) Cleaned Data, (3) Dummy Variables, (4) Simple Regression, (5) Multiple Regression, (6) Prediction & Residual, (7) Model Comparison. The original dataset is preserved on its own sheet.

### Task 3 — Create Dummy Variables

Encoded `store_type` and `region` as dummy (0/1) variables, dropping one level each to avoid the dummy-variable trap. **Reference categories:** store_type = Airport, region = East. Approach documented in `outputs/model_equations.md`.

### Task 4 — Run Simple Regression Models

Ran 3 simple models (monthly_sales ~ one variable):

- footfall: R2 = 0.7363 (strongest single driver)
- marketing_spend: R2 = 0.1672
- avg_discount_pct: R2 = 0.0083
  Each documents equation, R2, coefficient, p-value and interpretation. Evidence: `screenshots/simple_regression_output.png`.

### Task 5 — Run Multiple Regression Model

One model with 11 predictors (footfall, marketing_spend, customer_rating, inventory_availability_pct, avg_discount_pct + store_type & region dummies): **R2 = 0.8321, adjusted R2 = 0.8261, RMSE = 42,459.92**. Intercept, coefficients, p-values, direction and business meaning are interpreted; weak variables flagged. Evidence: `screenshots/multiple_regression_output.png`.

### Task 6 — Compare Models

`analysis/model_comparison.md` and `outputs/regression_summary.xlsx` compare all models (variables, R2, significant variables, usefulness, limitations). Best simple R2 = 0.7363 vs multiple R2 = 0.8321. Evidence: `screenshots/model_comparison_preview.png`.

### Task 7 — Residual Analysis

`analysis/residual_analysis.md` computes predicted sales and residuals for the final model, lists the 5 largest positive and 5 largest negative residuals, and interprets them (under/over-prediction by store type/region). Evidence: `screenshots/residuals_preview.png`.

### Task 8 — Write Model Equations

`outputs/model_equations.md` gives the simple and multiple equations, explains every coefficient and the dummy variables, states the reference categories, and names the final model and why.

### Task 9 — Write Final Recommendation

`outputs/final_recommendation.md` answers which factors matter most, what leadership should focus on, what not to over-interpret, the recommended action, risks/limitations, and why association is not causation.

---

## 5. Dummy Variable Approach

store_type and region dummies with one reference level each (store_type = Airport, region = East); a dummy coefficient is the sales difference vs its reference, holding other variables constant.

## 6. Model Comparison Summary

Best simple model: footfall (R2 = 0.7363). Multiple model: R2 = 0.8321, adjusted R2 = 0.8261, RMSE = 42,459.92. Significant predictors: footfall, marketing_spend, customer_rating, inventory_availability_pct, store_type_High Street, store_type_Residential, region_South, region_West.

## 7. Final Model Selected

Multiple regression (footfall, marketing_spend, customer_rating, inventory_availability_pct, avg_discount_pct + store_type & region dummies) — highest explanatory power with interpretable drivers.

## 8. Business Recommendation

Focus on **footfall** and **inventory availability** (strongest significant drivers); use **marketing spend** as a supporting lever; avoid over-interpreting weak predictors (avg_discount_pct, store_type_Mall, region_North). Detail in `outputs/final_recommendation.md`.

## 9. Assumptions and Limitations

- Missing predictors median-imputed.
- OLS linearity/independence assumed; coefficients are associational, not causal.
- R2 = 0.8321 leaves unexplained variation (seasonality, local factors).

## 10. Screenshots Included

| File                                       | Shows                          |
| ------------------------------------------ | ------------------------------ |
| screenshots/simple_regression_output.png   | A simple regression output     |
| screenshots/multiple_regression_output.png | Multiple regression output     |
| screenshots/residuals_preview.png          | Predicted values and residuals |
| screenshots/model_comparison_preview.png   | Model comparison table         |

### Folder Structure

```
harshwardhan_srivastava_bitsom_ba_2511581_part3_regression_insights/
├── README.md
├── data/business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
└── screenshots/
    ├── simple_regression_output.png
    ├── multiple_regression_output.png
    ├── residuals_preview.png
    └── model_comparison_preview.png
```
