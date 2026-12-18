# Online Shopping Behavior Segmentation

**Gopi Bellamkonda** · Academic data science portfolio project

K-Means customer segmentation on online shopping behavior survey data with elbow, silhouette, and PCA profiling.

## Overview

This project cleans and encodes survey responses, compares candidate values of k, fits K-Means, and profiles the resulting clusters with visual summaries.

## Approach

- Cleaned the survey data and selected behavioral features.
- Used elbow and silhouette scores to assess candidate cluster counts.
- Fit K-Means and profiled clusters with PCA visualization.

## Key results

| k | Silhouette | Inertia |
|---|---|---|
| 2 | 0.0961 | 11396.5500 |
| 3 | 0.0789 | 10828.0700 |
| 4 | 0.0791 | 10464.7200 |
| 5 | 0.0808 | 10138.0800 |
| 6 | 0.0761 | 9857.0800 |

Metrics are reproduced from `portfolio/reports/clustering_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute shopping_behavior_segmentation.ipynb --output shopping_behavior_segmentation.executed.ipynb
```

## Data

Kaggle Amazon consumer behavior survey data. The raw archive is retained locally and is not present in the current committed tree.

## Notes

Low silhouette scores indicate weak cluster separation in this encoding; clusters are exploratory rather than definitive segments. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
