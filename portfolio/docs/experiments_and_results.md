# Experiments and Results

## Setup
- 602 rows, 22 usable columns after cleaning.
- Standardized encoded features.

## K selection
| k | Silhouette | Inertia |
|---:|---:|---:|
|2|0.0961|11396.55|
|3|0.0789|10828.07|
|4|0.0791|10464.72|
|5|0.0808|10138.08|
|6|0.0761|9857.08|
|7|0.0679|9595.45|

## Selected model
K=3 chosen for interpretability despite weak separation. Cluster sizes: 0=177, 1=190, 2=235.
