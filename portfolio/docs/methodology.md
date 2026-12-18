# Methodology

- Data: Amazon Customer Behavior Survey CSV (602 rows) from zip.
- Removed duplicate column name; dropped Timestamp.
- Factorized categorical responses; standardized features.
- KMeans tested for k=2..7; silhouette/elbow reported.
- Final exploratory model: KMeans k=3, random_state=42.
- PCA used for 2D visualization only.
