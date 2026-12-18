# Online Shopping Behavior Segmentation (Clustering)

## Overview
This project performs exploratory segmentation of Amazon customer behavior survey responses using K-Means clustering. It is a reproducible portfolio package built from the original proposal/materials in this folder.

## Research question
Can customer survey responses be segmented into interpretable behavioral groups using unsupervised clustering?

## Dataset
- `Amazon Customer Behavior Survey.csv` (602 rows, 23 columns; one duplicate column name removed during cleaning). Local archive used during execution; raw archive not committed to GitHub.
- Source noted in materials: Kaggle (swathiunnikrishnan / Amazon consumer Behaviour Dataset)

## Method
- Dropped Timestamp; encoded categorical responses; standardized features
- K selection diagnostics: elbow (inertia) and silhouette for k=2..7
- K-Means (k=3, random_state=42, n_init=10)
- PCA 2D projection for visualization; cluster profiling

## Results (executed run)
- Silhouette scores were low (k=2: 0.096, k=3: 0.079, k=4: 0.079, k=5: 0.081, k=6: 0.076, k=7: 0.068), indicating weak cluster separation in this encoding.
- K=3 selected as an exploratory/interpretable segmentation (cluster sizes: 0=177, 1=190, 2=235).
- See `reports/cluster_profile.csv` and figures in `reports/figures/`.

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute shopping_behavior_segmentation.ipynb --output shopping_behavior_segmentation.executed.ipynb
```

## Limitations
- Small self-reported survey (602 rows).
- Factorized encoding imposes arbitrary order on nominal categories.
- Low silhouette = overlapping segments; clusters are exploratory only.

## Authorship / attribution
- Original proposal/report materials were present locally; portfolio code/documentation was prepared by Gopi Bellamkonda.
- Author: **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
