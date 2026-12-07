# ebdnb Booking Analytics

GIU BINF 503 AI in Business coursework project. This is a standalone AI project repository, separate from the ebdnb marketplace application.

## Dataset

`data/ebdnb-synthetic-bookings-v1.csv` contains 2,000 deterministic, team-generated synthetic booking records with 53 fields. All guest/listing IDs are fictional; there are no real guest names, contact details, account identifiers, or payment records. The team reports that the TA approved the synthetic dataset. It is not a public benchmark or a sample of actual marketplace activity.

This GitHub repository is currently private. The TA will need repository access to open the CSV; do not submit its link until access is arranged. Retain the TA confirmation with the course submission.

## Analysis

The notebook follows the supplied lecture labs: inspection and cleaning, exploratory data analysis, feature preparation, grouped train/test splits, model comparison and business interpretation. Classification is the primary task (`isCancelled`); regression (`totalPriceCents`) and guest-profile clustering are additional analyses.

Included model families: most-frequent and logistic-regression classification baselines, decision tree, random forest, and XGBoost/Gradient Boosting; linear-regression baseline, decision-tree regressor, random-forest regressor, and XGBoost/Gradient Boosting; and KMeans clustering with silhouette comparison. Guest profiles remain separated across model-validation folds.

## Run the notebook

Use Python 3.12 or newer, from this folder:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab notebooks/ebdnb_ai_business_project.ipynb
```

The notebook locates the CSV in `data/` and saves executed outputs. It uses XGBoost when its native runtime works; otherwise it clearly labels and uses scikit-learn Gradient Boosting. The local execution on macOS completed all 34 code cells without errors using that fallback.
