# Identifying Outlier Reviewers on TripAdvisor Using Anomaly Detection

**Repository name:** `Anomaly_Detection_TripAdvisor_TMP`

## Problem statement
This project applies unsupervised learning to identify reviewer profiles whose average ratings across museums, parks, restaurants, and nightlife differ from the broader population. It compares Isolation Forest (tree-based isolation) with DBSCAN (density-based noise detection). The output is an investigation shortlist, not a verified fraud label.

## Dataset
- File: `data/tripadvisor_reviews.csv`
- Rows: **980**
- Columns: `user_id` plus four average category ratings.
- Missing values in the supplied file: **0**
- Unique user IDs: **980**
- Note: the CSV supplied with this project is the dataset used for the analysis. Its source/provenance was not independently verified; do not describe it as an official TripAdvisor export unless you can establish that provenance.

## Methods
1. Inspect data quality and rating distributions.
2. Standardize the four numeric rating features; exclude `user_id` from modeling.
3. Run Isolation Forest with `contamination=0.01`, `n_estimators=300`, `random_state=42`.
4. Run DBSCAN with `eps=1.2`, `min_samples=8`; inspect alternative epsilon values using a k-distance plot.
5. Use PCA for 2D visualization only, then profile and compare anomaly groups.

## Summary of findings (reproducible on the included CSV)
- Isolation Forest flags **10 users (1.02%)** under the chosen 1% contamination setting.
- DBSCAN flags **38 users (3.88%)** as noise at `eps=1.2`, `min_samples=8`.
- **10 users** are flagged by both methods; overlap/Jaccard = **26.3%**.
- The model outputs are parameter-dependent and should be interpreted as unusual rating profiles, not proof of manipulation.

## Business recommendations
- Route users flagged by both models to a higher-priority manual review queue.
- Use single-model flags as lower-priority signals and inspect category-level rating patterns.
- Before moderation, add review count, rating variance, timestamps, text signals, venue context, account age, and verified-visit signals.
- Do not suspend or penalize users solely because an unsupervised model labels them anomalous; measure false positives with human-reviewed samples.

## Repository structure
```text
Anomaly_Detection_TripAdvisor_TMP/
├── data/
│   └── tripadvisor_reviews.csv
├── notebooks/
│   ├── 01_isolation_forest.ipynb
│   └── 02_dbscan.ipynb
├── outputs/
│   ├── isolation_forest_pca.png
│   └── dbscan_pca.png
├── presentation/
│   └── TripAdvisor_Anomaly_Detection.pptx
├── README.md
└── requirements.txt
```

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
Open each notebook from the `notebooks/` folder and run cells in order. The relative dataset path expects the repository structure above.

## Reproducibility and limitations
- Random state is fixed at 42 for Isolation Forest and PCA.
- DBSCAN parameters are explicitly reported and should be sensitivity-tested.
- No ground-truth fraud labels are included, so supervised precision/recall cannot be calculated.
- The dataset contains aggregated ratings only; it does not include review text, timestamps, or venue-level records.
