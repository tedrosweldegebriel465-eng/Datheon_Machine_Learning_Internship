# Datheon Machine Learning & Data Science Internship

Repository for the Datheon ML & Data Science Internship project (**Ref:** `DT-2026-PT4O6`).

> **Status:** All task notebooks have been structured, audited, and prepared with sanity checks. Notebook execution outputs are currently pending local dataset placement in `data/` (no outputs are fabricated or committed without real data).

---

## Repository Structure

```text
Datheon_Machine_Learning_Internship/
├── data/                         # Local CSV datasets (gitignored)
├── task2_housing/
│   └── housing.ipynb             # Regression: California housing prices
├── task3_churn/
│   └── churn.ipynb               # Classification: Telco customer churn
├── task5_segments/
│   └── segments.ipynb            # Clustering: Mall customer segmentation
├── task6_forecast/
│   └── forecast.ipynb            # Forecasting: Airline passenger time series
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Environment Setup

Create and activate a virtual environment, then install dependencies:

### Windows (PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## Dataset Placement

Datasets are intentionally excluded from version control via `.gitignore`. Place the following four CSV files inside `data/` before running the notebooks:

| Task | Expected File Path | Notebook |
|---|---|---|
| Task 2 | `data/housing.csv` | `task2_housing/housing.ipynb` |
| Task 3 | `data/telco_churn.csv` | `task3_churn/churn.ipynb` |
| Task 5 | `data/Mall_Customers.csv` | `task5_segments/segments.ipynb` |
| Task 6 | `data/airline_passengers.csv` | `task6_forecast/forecast.ipynb` |

All notebooks load their dataset using relative paths (`../data/<filename>.csv`), so run each notebook with its task folder as the working directory.

---

## Running & Verifying the Notebooks

1. Open the repository in VS Code or launch Jupyter inside the activated environment:
   ```powershell
   jupyter notebook
   ```
2. Select the `.venv` Python kernel (`ipykernel`).
3. Run each notebook from top to bottom (**Run All**) once its CSV file is in `data/`.
4. Verify that the final assertions cell in each notebook passes with no errors.

---

## Completed Tasks Overview

### Task 2 — Housing Price Regression (`task2_housing/housing.ipynb`)
- Performs missing-value inspection and checks the California housing `$500,001` target cap/censoring ceiling.
- Splits into train/test sets before imputation, then applies a fresh `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns; most-frequent imputation + `OneHotEncoder` for categorical columns) independently per model.
- Compares `DummyRegressor(strategy="mean")`, `LinearRegression`, `Ridge` (`GridSearchCV`), and `Lasso` (`GridSearchCV`) using 5-fold cross-validation.
- Reports RMSE and MAE in USD (`$`), prints tuned hyperparameters, dynamically plots actual vs. predicted prices for the lowest-RMSE model, and runs sanity assertions.

### Task 3 — Customer Churn Classification (`task3_churn/churn.ipynb`)
- Drops `customerID`, coerces `TotalCharges` to numeric, and validates `Churn` strictly contains `"Yes"`/`"No"` values.
- Uses a stratified 80/20 split (`random_state=42`) and independent preprocessors for `RandomForestClassifier` (`class_weight="balanced"`) and `XGBClassifier` (`scale_pos_weight`).
- Evaluates ROC-AUC, plots ROC curves, reports classification metrics (`zero_division=0`), compares precision/recall/contacted counts across probability cut-offs `0.3`, `0.5`, and `0.7` for **both** models, and runs sanity assertions.

### Task 5 — Customer Segmentation (`task5_segments/segments.ipynb`)
- Excludes `CustomerID`, `Gender`, and `Age` so clustering operates cleanly on `Annual Income (k$)` and `Spending Score (1-100)`.
- Standardizes features with `StandardScaler`, evaluates K-Means silhouette scores across `k = 2..8`, and plots inverse-transformed centroids.
- Assigns business-friendly segment names and marketing action recommendations dynamically from cluster profiles, and verifies row counts, cluster totals, and expected `k`.

### Task 6 — Time-Series Forecasting (`task6_forecast/forecast.ipynb`)
- Parses and sorts monthly dates, validates monotonic unique timestamps with no missing values, and creates a chronological 12-month holdout (no random leakage).
- Passes `train_y` explicitly to seasonal and growth-adjusted baselines (with zero-denominator protection) and compares them against `LinearRegression` trained on `shift(12)` and `shift(13)` lags.
- Evaluates all methods with `sklearn.metrics.mean_absolute_error`, plots actual vs. forecasted passenger counts with labeled axes, and verifies leakage-free chronological splits with assertions.

---

## Sample Outputs & Verification

> **Pending local execution:** Populate the metrics and screenshot placeholders below after placing the 4 CSV datasets in `data/` and running each notebook from top to bottom.

| Task | Notebook | Key Metrics (Fill After Running) | Screenshot / Plot Placeholder | Verification Check |
|---|---|---|---|---|
| **Task 2** | `task2_housing/housing.ipynb` | Best model: `<TBD>` · RMSE: `$<TBD>` · MAE: `$<TBD>` · R²: `<TBD>` · Capped at `$500,001`: `<TBD>%` | `<!-- Add actual-vs-predicted plot screenshot -->` | Pending (`All Task 2 checks passed.`) |
| **Task 3** | `task3_churn/churn.ipynb` | RF ROC-AUC: `<TBD>` · XGB ROC-AUC: `<TBD>` · Chosen cut-off (`0.3` / `0.5` / `0.7`): `<TBD>` | `<!-- Add ROC curve plot screenshot -->` | Pending (`All Task 3 checks passed.`) |
| **Task 5** | `task5_segments/segments.ipynb` | Best `k`: `<TBD>` · Peak silhouette score: `<TBD>` · Distinct segments: `<TBD>` | `<!-- Add silhouette & cluster centroid plot screenshot -->` | Pending (`All Task 5 checks passed.`) |
| **Task 6** | `task6_forecast/forecast.ipynb` | Seasonal naive MAE: `<TBD>` · Growth baseline MAE: `<TBD>` · Lagged LR MAE: `<TBD>` | `<!-- Add 12-month forecast comparison plot screenshot -->` | Pending (`All Task 6 checks passed.`) |
