# DV2657 - Credit Card Fraud Detection Under Extreme Class Imbalance

**Authors:** Mahmoud Z A Nijim and Hamza Tauqeer  
**Course:** DV2657 Research Methodology VT26 LP3 (Blekinge Institute of Technology)

## What This Notebook Does

The notebook `notebooks/DV2657_CCFraud_Project.ipynb` runs the full fraud-detection study:

1. Loads and audits the dataset (`creditcard.csv`).
2. Builds two evaluation protocols:
- Track A: stratified split + CV.
- Track B: chronological split by `Time`.
3. Trains multiple models and imbalance strategies.
4. Computes metrics (PR-AUC, ROC-AUC, Precision, Recall, F1, `R@P90`).
5. Exports result tables and figures to `outputs/`.

## Prerequisites

- Python 3.10+ recommended.
- `creditcard.csv` must be in the repository root.
- Jupyter Notebook installed (included below in dependencies).

## Notebook Setup

```bash
# 1) Create and activate environment
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1

# 2) Install notebook dependencies (embedded here)
pip install "numpy>=1.24" "pandas>=2.0" "scikit-learn>=1.3" "imbalanced-learn>=0.11" "xgboost>=1.7" "matplotlib>=3.7" "seaborn>=0.12" "scipy>=1.10" "nbformat>=5.9" "jupyter>=1.0" "python-pptx>=0.6.23"

# 3) Open notebook
jupyter notebook notebooks/DV2657_CCFraud_Project.ipynb
```

## How To Run The Notebook

1. Open `notebooks/DV2657_CCFraud_Project.ipynb`.
2. Set kernel to the `.venv` Python interpreter.
3. Run `Kernel -> Restart & Run All` for a clean full run.
4. Wait for all training/evaluation cells to finish.
5. Confirm generated artifacts in `outputs/`.

## Expected Outputs

After a successful run, you should get at least:

- `outputs/dataset_summary.csv`
- `outputs/full_results.csv`
- `outputs/best_results.csv`
- `outputs/best_table.tex`
- `outputs/pr_curves.png`
- `outputs/bar_comparison.png`
- `outputs/report_figures/` (advanced visuals if generated)

## Troubleshooting

- `FileNotFoundError: creditcard.csv`:
  Place `creditcard.csv` in the repo root.
- `ModuleNotFoundError`:
  Re-activate `.venv` and re-run the `pip install ...` command above.
- Notebook kernel mismatch:
  Re-select the `.venv` interpreter in Jupyter, then restart kernel.
- Slow run:
  XGBoost/grid search can take time; let all cells complete before checking outputs.

## Notebook Path

- `notebooks/DV2657_CCFraud_Project.ipynb`
