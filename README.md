# 🏠 House Prices — Advanced Regression

Machine-learning solutions for the classic [Kaggle *House Prices: Advanced Regression Techniques*](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) problem — predicting final sale prices from 79 explanatory features.

## Overview
Two complementary approaches, from a quick baseline to a competitive gradient-boosted solution:

| Notebook | Approach | Highlights |
|---|---|---|
| `house-prices-random-forest.ipynb` | Random Forest baseline | Fast, interpretable starting point |
| `house-prices-lightgbm.ipynb` | LightGBM + feature engineering + ensembling | Competitive leaderboard solution |

## Techniques
- **EDA** — distribution analysis, missing-value patterns, correlation with target
- **Feature engineering** — handling skew (log-transform of `SalePrice`), encoding categoricals, derived features
- **Modeling** — Random Forest, **LightGBM** gradient boosting, ensembling
- **Validation** — cross-validation, RMSE on log-price

## Run it
```bash
pip install -r requirements.txt
# Download the competition data from Kaggle into ./data
#   kaggle competitions download -c house-prices-advanced-regression-techniques
jupyter notebook house-prices-lightgbm.ipynb
```

> Data is **not** committed — download `train.csv` / `test.csv` from the Kaggle competition page.

## Author
**Vamshi Krishna Damidi** — Data & AI Engineer
🌐 [Portfolio](https://vkdvamshi.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/vamshi-krishna-damidi-b6434512/) · 🐙 [GitHub](https://github.com/vkdvamshi)
