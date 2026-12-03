# Smart Shelf — Spoilage Risk & Markdown Decision Support

An interactive Streamlit decision-support application for exploring estimated perishable spoilage risk (`Track 3A`), simulated sell-through under markdown (`Track 3B`), and discrete discount-depth recommendations (`Track 3C`) across an inventory snapshot (`Manager View`) and hypothetical batches (`Simulator Mode`).

## Important Limits & Caveats

- **Advisory estimates only:** All recommendations, expected-profit figures, and Value-at-Risk (`cost units`) numbers are **simulated model estimates** — never guaranteed outcomes.
- **No claims of proven lift:** This project makes **no claim** of proven profit lift or waste reduction.
- **Inconclusive observed-data backtest:** Observed-data backtesting (`Lane 1`) was inconclusive (`-$1.4421/unit`, 95% CI `[-$3.2437, +$0.3666]`); positive profit figures (`Lane 2`) are simulated.
- **Rule-based discount assignment:** Historical discounts follow a deterministic store rule; about **69%** (`69.06%`) of test batches fall in `R0` (zero historical discount evidence) and receive **no discount recommendation**.
- **Relative risk bands:** Risk bands (`Lower`, `Typical`, `Elevated`, `Highest`) are **relative** to training-period out-of-fold predicted probabilities (`P50 / P80 / P95`), not absolute risk guarantees.
- **Synthetic data & dataset provenance:** Trained and evaluated on synthetic retail data (`~0.59` ROC-AUC ceiling on Track 3A). The CSV files in `data/processed/` are processed copies derived from the Kaggle **"Perishable Goods Management"** dataset.

## Run Locally

1. Use **Python 3.11** (required by `numpy==2.3.5` and `scipy==1.16.3`) and install the pinned dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(On Debian/Ubuntu Linux, ensure `libgomp1` from `packages.txt` is installed for LightGBM.)*

2. Launch the Streamlit app from the repository root:
   ```bash
   python -m streamlit run app.py
   ```
