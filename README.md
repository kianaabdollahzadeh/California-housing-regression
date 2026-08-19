# California Housing: Regression + Clustering

Two parts on the classic California housing dataset:

1. **Regression** — Linear Regression predicting `median_house_value`, with
   plain, feature-scaled, and 10k-row-subsample variants.
2. **Clustering** — K-Means on `longitude`/`latitude` to find geographic
   clusters, with a silhouette-score sweep over k = 3–19 to pick the best k.

## Results (unscaled linear regression)

| Metric | Value |
|---|---|
| MAE | 51,810 |
| RMSE | 71,133 |
| R² | 0.614 |
| MAPE | 30.97% |

Best k for geographic clustering: **k = 5** (silhouette ≈ 0.057, the only
positive score in the sweep).

## Dataset

Expects `housing.csv` (the standard California housing prices dataset,
widely available on Kaggle) at `data/housing.csv`.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook housing_analysis.ipynb
```
