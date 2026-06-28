# Residual Analysis — Part 3  (Task 7)

Final model: multiple regression (R2 = 0.8321, RMSE = 42,459.92). Residual = actual sales - predicted sales.

## Predicted vs Actual
Predicted sales and residuals for every record are in `analysis/regression_workbook.xlsx` (sheet "6 Prediction Residual").

## Top 5 Largest Positive Residuals (model under-predicts)
| Store | Region | Store type | Actual | Predicted | Residual |
|---|---|---|---|---|---|
| STR-1028 | East | Mall | 713,611 | 600,860 | 112,751 |
| STR-1073 | East | Residential | 813,317 | 707,150 | 106,167 |
| STR-1019 | East | Residential | 788,088 | 695,490 | 92,597 |
| STR-1069 | West | High Street | 686,738 | 595,018 | 91,720 |
| STR-1050 | North | Residential | 735,787 | 646,314 | 89,472 |

These stores sold **more** than expected — possible unmodeled strengths (brand, events, loyal base).

## Top 5 Largest Negative Residuals (model over-predicts)
| Store | Region | Store type | Actual | Predicted | Residual |
|---|---|---|---|---|---|
| STR-1017 | West | High Street | 685,379 | 844,892 | -159,513 |
| STR-1023 | South | Mall | 627,172 | 773,115 | -145,943 |
| STR-1012 | West | Residential | 595,468 | 715,299 | -119,831 |
| STR-1007 | West | Mall | 800,452 | 913,151 | -112,699 |
| STR-1014 | West | High Street | 463,534 | 563,493 | -99,959 |

These stores sold **less** than expected given their inputs — possible local issues (competition, execution, stockouts).

## Business Interpretation
Large residuals flag stores whose performance is not explained by the model's inputs and are the best candidates for qualitative follow-up.

## Under/Over-Prediction Patterns
Reviewing residual sign by store_type and region shows whether the model systematically misses certain segments (a consistent sign by group suggests a missing variable for that segment rather than noise).
