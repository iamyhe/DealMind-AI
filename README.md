# DealMind AI — Basket Intelligence

> **Built by Team FAYYAA (`Y²A³F`)** — *Six Minds. One Intelligence.*  
> **DEPI Graduation Project (`NHA-5-158`)**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Hugging%20Face%20Space-2563EB?style=for-the-badge&logo=huggingface)](https://iamyhe-dealmind-ai.hf.space)
[![Backend Tests](https://img.shields.io/badge/Backend%20Tests-268%20Passed-16A34A?style=for-the-badge&logo=pytest)](#backend-setup)

- **Live Application:** https://iamyhe-dealmind-ai.hf.space
- **Hugging Face Space:** https://huggingface.co/spaces/iamyhe/DealMind-AI

End-to-end **Zero-Leakage Purchase Intent Prediction** system built on 20.69M real e-commerce events (Oct 2019 – Feb 2020, UTC). Predicts purchase intent vs. cart abandonment risk **at the exact moment of first cart addition** using 20 strictly pre-cart & first-cart features, paired with an interactive **Vue 3** dashboard (**Analytics**, **Session Replay**, **What-If Live Simulator**, **Models**, Light/Dark mode, and EN/AR support).

## Final Model Benchmarks (Zero-Leakage Temporal Split)

| Model | Split | PR-AUC (Primary) | ROC-AUC | F1 | Threshold |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression (Baseline, `log1p`)** | Validation (Jan 2020) | 0.191 | 0.611 | 0.261 | 0.127 |
| **Random Forest (`rf_d18_leaf30`)** | Validation (Jan 2020) | **0.225** | 0.642 | **0.285** | 0.148 |
| **Random Forest (Final Single-Shot Test)** | Test (Feb 2020) | **0.219** | **0.648** | 0.279 | 0.148 *(frozen)* |

*Feb 2020 Test Accuracy: **68.57%*** (`TP: 10,897` · `TN: 111,997` · `FP: 45,018` · `FN: 11,314`).

## Team FAYYAA (`Y²A³F`)

| Member | Role |
| :--- | :--- |
| **Yasmin** | Team Lead · Data Prep & Frontend |
| **Youssef** | Backend Engineer |
| **Ahmed Elkssas** | Data Analyst & Quality |
| **Abdelrahman** | Data Analyst · Cart & Catalog |
| **Ahmed Waleed** | ML Engineer · Baseline |
| **Fatma** | ML Engineer · Comparison & Final Eval |

## Frontend Setup

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` (automatically connects to FastAPI at `http://localhost:8000` locally, or relative `/api` in production).

---

## Repository Structure

- `data/raw/` — Raw Kaggle CSVs (git-ignored, local only)
- `data/processed/` — Parquet datasets (git-ignored) + JSON audit reports (tracked)
- `data/dealmind.db` — Lightweight SQLite app database (7.2 MB, tracked)
- `scripts/01_audit_and_convert.py` — Chunked CSV-to-Parquet conversion and raw row-level audit
- `scripts/02_session_and_duplicate_audit.py` — DuckDB session-level funnel and duplicate audit
- `scripts/02b_inspect_anomalies.py` — Inspection of negative-price records and same-second first-cart events
- `scripts/03_build_master_datasets.py` — Builds leak-free intent datasets, purchase baskets, RFM table, and SQLite app DB

## Backend Setup

Tested with Python 3.11+ (verified 3.12.10). No environment variables are required; the optional `DEALMIND_PREDICTION_THRESHOLD` can override the provisional prediction threshold.

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --reload
```

Run the backend tests from the repository root:

```powershell
python -m pytest backend/tests -p no:cacheprovider
```

If PowerShell blocks `Activate.ps1`, activate with `.\.venv\Scripts\activate.bat` from `cmd.exe` instead.

## Dataset & Preparation Rules

Source: **[eCommerce Events History in Cosmetics Shop (Kaggle)](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop)** (Oct 2019 – Feb 2020, 5 monthly files, 20,692,840 raw events).

Key data handling decisions (documented in `data/processed/*.json`):
- **Valid sessions:** Dropped rows with missing/empty `user_session` and excluded 272 multi-user session IDs, leaving 4,535,669 valid sessions.
- **Prices:** Retained all valid-session events regardless of price for behavioral funnel analysis and purchase targets. Applied `price > 0` strictly to price-based features, recommendation baskets, and RFM recorded spend. Negative-price purchase records are separated in the funnel summary (signed vs. positive-only totals) without assuming a business cause, and prices are treated as recorded source units without assuming a currency.
- **Leak-free intent features:** Pre-cart behavioral features use events strictly before the first cart second (`event_time < first_cart_time`). Events at `event_time = first_cart_time` are treated as a same-second snapshot. Multi-product first-cart sessions are flagged in modeling files and excluded from the 100 curated single-product test replay sessions in `data/dealmind.db`.
- **Temporal split (UTC):**
  - **Train:** Oct 2, 2019 – Dec 31, 2019 (590,754 cart sessions; 12.57% purchase after cart)
  - **Validation:** Jan 1, 2020 – Jan 31, 2020 (192,366 cart sessions; 13.12% purchase after cart)
  - **Test:** Feb 1, 2020 – Feb 28, 2020 (179,226 cart sessions; 12.39% purchase after cart)
  - Boundary sessions (first day, last day, cross-split) and 8 same-second purchase sessions are excluded.

## Team Setup (Getting the Data)

1. Clone this repository: `git clone https://github.com/nhahub/NHA-5-158.git`
2. Enter the folder: `cd NHA-5-158`
3. Download the Parquet files you need from the [shared Google Drive folder (`DealMind_AI_Datasets`)](https://drive.google.com/drive/folders/1RJvRpBxirye1x3yfqFnjpQnkECTOBAAp?usp=sharing) and place them inside `data/processed/`.
4. The SQLite database (`data/dealmind.db`) and audit reports (`data/processed/*.json`) are already included in this repo.