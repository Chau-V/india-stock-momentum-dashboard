# NIFTY 50 Momentum & Relative Strength Dashboard

[![Open Live Dashboard](https://img.shields.io/badge/Open_Live_Dashboard-NIFTY_50_Momentum-10b981?style=for-the-badge)](https://chau-v.github.io/india-stock-momentum-dashboard/)

**Direct Link:** [https://chau-v.github.io/india-stock-momentum-dashboard/](https://chau-v.github.io/india-stock-momentum-dashboard/)

An interactive NSE NIFTY 50 momentum screener and dashboard powered by Python, Pandas, `yfinance`, Tailwind CSS & JavaScript, and quantitative Indian market analysis scripts.

---

## Overview

This project combines **deterministic quantitative screening** with **modular skill-driven automation** for daily equity analysis across all 50 NIFTY 50 constituents:

* **Zero Numerical Hallucination:** Rather than asking an AI model to calculate returns, moving averages, or relative strength in-context, quantitative computations are executed by modular Python domain engines (`regime.py`, `momentum.py`, `ta.py`) communicating through structured `--json` contracts.
* **Single Pipeline, Multiple Delivery Modes:** One core scan and HTML builder (`run_momentum_scan.py`) powers a static HTML report, an interactive Jupyter research notebook (`nifty50_momentum_lab.ipynb`), a local auto-refreshing API server (`live_dashboard_server.py`), a GitHub Pages scheduled deployment, and an interactive Streamlit web app (`streamlit_app.py`).

---

## Features

* **1–99 Relative Strength (RS) Ratings:** Recency-weighted 3M / 6M / 9M / 12M returns (`40% / 20% / 20% / 20%`) ranked across all 50 NIFTY 50 constituents.
* **Momentum Signals:** Detects short-term momentum bursts (`+4%+` out of a quiet base on rising volume), episodic pivots (`+5%+` opening gaps on `>= 3x` 50-day volume), and RS leaders near 52-week highs.
* **Market Regime & Indicators:** Tracks NIFTY market regime (`Confirmed`, `Pressure`, `Rally`, `Correction`), India VIX, Wilder `RSI(14)`, `50 / 200 DMA` alignment, 20-day average turnover (`₹ Cr`), and NIFTY 50 intraday OHLC + 52-week High/Low snapshots.
* **Interactive Dashboard:** Animated pipeline walkthrough, sector average RS breakdown, sortable/filterable 50-stock screener table, and 60-day price sparklines.
* **Cloud Auto-Updates & Live Refresh:** Automatically refreshes and redeploys to GitHub Pages **every 15 minutes during NSE market hours (09:15–15:45 IST, Monday–Friday)** via GitHub Actions, plus on-demand live rescans in Streamlit and the local server (`Manual` or custom `Auto` refresh intervals).

---

## End-to-End Data & Quantitative Pipeline

### 1. Batch Time-Series Ingestion & Normalization
* Threaded `yfinance` calls fetch **2 years (`period="2y"`)** of daily OHLCV history across all **50 NIFTY 50 `.NS` constituents**, the benchmark index **`^NSEI`**, and volatility index **`^INDIAVIX`**.
* Intraday **`1m` bars (`period="5d"`)** for `^NSEI` are timezone-normalized from UTC to **IST (`+05:30`)** and merged with `fast_info` quotes to capture session Open / High / Low timestamps alongside rolling **52-week High/Low** dates.
* Raw DataFrames are flattened and normalized into standard `Date,Open,High,Low,Close,Volume` time-series CSVs before downstream analysis.

### 2. Macro Market Regime Classification (`regime.py`)
* Evaluates overall market health before stock selection (`Confirmed`, `Pressure`, `Rally`, `Correction`) directly from index price/volume tape:
  * Tracks **25-session distribution-day clusters**, **correction / rally-attempt / follow-through-day state transitions**, **50 / 200 DMA trend alignment**, **52-week drawdown depth**, and **India VIX**.
  * Aggregates signals into a **0–100 composite risk score** with an exposure ceiling and position-sizing stance.

### 3. Cross-Sectional Factor Ranking & Signal Detection (`momentum.py`)
* **Relative Strength (`1–99` Percentile Rank):** Evaluates cross-sectional momentum across `63` (3M), `126` (6M), `189` (9M), and `252` (12M) trading sessions using **`40 / 20 / 20 / 20`** weights, combined with 52-week high proximity and RS-line breakouts relative to `^NSEI`.
* **Regime-Conditioned Scanning (`scan`):** Ranks momentum bursts, episodic pivots, and RS leaders conditioned on the active `--regime` state, incorporating India-specific microstructure checks such as NSE circuit bands (`2 / 5 / 10 / 20%`), upper-circuit locks, and ₹-crore liquidity floors.

### 4. Technical Feature Enrichment & Explainability (`ta.py` & Pandas)
* Enriches every ticker with **Wilder `RSI(14)`**, **`50 / 200 DMA`** trend flags, **20-day average turnover (₹ Cr)**, **60-day sparkline vectors**, and **NSE sector average RS aggregations**.
* Every candidate outputs human-readable trigger rationale and structured exports (`output/momentum_report.json` and `output/nifty50_rs_table.csv`) ready for downstream research or backtesting.

---

## Technical Specifications & Data Science Nuances

| Dimension | Specification / Nuance | Why It Matters in Production |
| :--- | :--- | :--- |
| **Explainable Rules vs. Black-Box ML** | Uses transparent multi-factor weights (`40/20/20/20`) and state-machine regime logic instead of opaque neural models | Financial screening requires full auditability (exact reason why a stock ranked and triggered) and avoids overfitting daily equity samples |
| **Regime-Gated Inference** | `scan` conditions signal qualification on `--regime` output from `regime.py` | Reduces false momentum breakouts during high-volatility or distribution-heavy markets |
| **Concurrency & Caching** | `streamlit_app.py` uses `@st.cache_data(ttl=15)` + `threading.Lock()`; `live_dashboard_server.py` serializes scans with `threading.Lock()` and hot-reloads updated JSON | Prevents concurrent `yfinance` rate-limit spikes under multi-user or auto-refresh traffic |
| **Cross-Platform I/O Isolation** | Skill subprocesses enforce `PYTHONUTF8=1` and `PYTHONIOENCODING=utf-8` | Eliminates Windows `cp1252` encoding failures when scripts output Unicode glyphs (`₹`, `→`, `≥`) |
| **Automated CI/CD Schedule** | `.github/workflows/momentum.yml` runs on `ubuntu-latest` (`Python 3.11`) every **15 minutes** during NSE hours (`09:15–15:45 IST`, Mon–Fri) and deploys to GitHub Pages | Zero local uptime required; keeps cloud snapshots synchronized throughout trading hours |
| **Empirical Data Caveats** | Uses delayed public `yfinance` feeds, unadjusted raw OHLCV (`auto_adjust=False`), and current NIFTY 50 constituents | Designed for swing/EOD screening rather than tick-level execution; multi-year backtests on current constituents should account for survivorship bias |

---

## Run Locally (Optional)

```bash
pip install -r requirements.txt
```

* **Static scan & open dashboard:**
  ```bash
  python run_momentum_scan.py
  ```
* **Local live server (Manual / Auto Refresh with custom interval on `http://127.0.0.1:8765/`):**
  ```bash
  python live_dashboard_server.py
  ```
* **Interactive Streamlit app (`http://localhost:8501/`):**
  ```bash
  streamlit run streamlit_app.py
  ```
* **Interactive Jupyter Notebook:** Open `nifty50_momentum_lab.ipynb`.

---

_Built by Chau using Python, Pandas, yfinance, Tailwind CSS & JavaScript. Served using GitHub Actions / Pages & Streamlit · Delayed Market Data · Educational analysis only — not SEBI-registered investment advice._
