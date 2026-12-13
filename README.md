# Oil Well Location: Profit and Risk Prediction

## Problem
OilyGiant must choose one of three regions to develop 200 new oil wells. The goal is the highest expected profit with a risk of loss below 2.5%.

## Data
Geological exploration data for three regions (100,000 points each): three anonymized features and the reserve volume per well.

## Approach
1. Linear regression per region to predict reserves per well.
2. Profit calculation for the top 200 predicted wells out of 500 explored, using actual volumes.
3. Bootstrapping (1,000 samples of 500 points) to estimate mean profit, 95% confidence interval and risk of loss.

## Results

| Metric | Value |
|---|---|
| Recommended region | Region 1 |
| Mean profit | 4.12 M USD |
| 95% CI | [0.27, 8.25] M USD |
| Risk of loss | 1.7% (limit 2.5%) |

## Notebook
[`oil_well_profit_prediction.ipynb`](oil_well_profit_prediction.ipynb)

## How to run
The notebook loads its data directly from [ZarRomM/Datasets](https://github.com/ZarRomM/Datasets), so it runs as is:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn lightgbm catboost statsmodels
jupyter notebook oil_well_profit_prediction.ipynb
```

## Tech stack
Python · pandas · scikit-learn · bootstrapping

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
