# Online Shopping Behavior Segmentation

K-Means customer segmentation on Amazon shopping behavior survey data with silhouette-based model selection.

## Problem
Segment online shoppers into behavior groups to support marketing/UX insights.

## Approach
Cleaned survey data, selected/encoded behavioral features, used elbow + silhouette to choose k, fit K-Means, and profiled clusters with PCA visualization.

## Results (from executed run)
| k | silhouette | inertia |
| --- | --- | --- |
| 2.0000 | 0.0961 | 11396.5500 |
| 3.0000 | 0.0789 | 10828.0700 |
| 4.0000 | 0.0791 | 10464.7200 |
| 5.0000 | 0.0808 | 10138.0800 |
| 6.0000 | 0.0761 | 9857.0800 |

> Metrics are from the executed notebook run saved in `portfolio/reports/clustering_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/shopping_behavior_segmentation.ipynb` — source notebook
  - `notebooks/shopping_behavior_segmentation.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute shopping_behavior_segmentation.ipynb --output shopping_behavior_segmentation.executed.ipynb
```

## Data
Kaggle Amazon Consumer Behaviour Dataset (survey CSV inside local `archive (15).zip`, 602 rows). Source noted in portfolio README.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
