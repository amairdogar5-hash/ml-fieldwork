# ML Fieldwork — Muhammad Umair

An independent browser-based Machine Learning portfolio for MATH 461. It features interactive synthetic datasets, charts, numerical results, mathematical explanations, and a knowledge check.

## Experiments
- Linear regression: ordinary least squares, test RMSE and R².
- K-nearest neighbors: class regions, adjustable k, held-out accuracy.
- K-means: iterative assignment and centroid updates, inertia.
- PCA: sample covariance eigendecomposition, projections and explained variance.

## Run
Open `index.html` in a modern browser; no server, dependencies or credentials required. For GitHub Pages, publish the default branch root in Settings → Pages. All example datasets are synthetic and educational, not empirical research claims.

Click a plot to add points, undo a point, generate new data, reset, and export the data and metrics as CSV. Sample-size/noise changes regenerate the dataset. The deterministic holdout uses a seeded ordering of generated observations; manually added points enter training. It is for demonstration only.

## Research workflow
- Run a five-level model robustness audit on controlled synthetic noise.
- Review model-specific bias, risks and validation strategies.
- Record model settings and metrics in the local research journal and export as CSV for comparisons.
