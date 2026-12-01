# Predicting Ontario Grocery Inflation Using US Trade Factors

Does cross-border trade data beat simple historical momentum when forecasting grocery prices?

MBAI 5100 | Prof. Amirohsen Golmohammadi

## Question
Can USD/CAD exchange rates and US food imports improve monthly grocery price forecasts over past prices alone?

## Data (Feb 2017 – Sep 2026, 116 monthly rows)
- Statistics Canada Table 18-10-0004-01: food CPI (Ontario and Canada)
- Bank of Canada: monthly USD/CAD exchange rate
- Statistics Canada Table 12-10-0178-01: US food imports (8 food groups)
- Tariff flag: 1 from March 2025 onward

## Method
Two OLS regression models trained on Feb 2017 – Sep 2025 (104 months) and tested on Oct 2025 – Sep 2026 (12 months):
- **Model 1 (baseline):** last month's Canada and Ontario CPI + calendar month
- **Model 2:** Model 1 + USD/CAD, US food imports, tariff flag

## Results (test set)
| Model | RMSE | MAE | R² |
|---|---|---|---|
| Naive (last month's CPI) | 1.40 | 1.03 | 0.40 |
| Model 1: without US factors | 1.01 | 0.95 | 0.69 |
| Model 2: with US factors | 1.26 | 1.15 | 0.52 |

US factors did not improve forecast accuracy.

## Files
- `groceryPrices_ols_model.ipynb`: modelling notebook
- `grocery_project_modelling_dataset.csv`: final cleaned dataset

## Team
Remi Idowu, Joseph Mukanda, Kashif Khan, Judith Adri, Patrick Onianwa
