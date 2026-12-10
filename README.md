# NIFTY 50 Momentum & Relative Strength Dashboard

[![Open Live Dashboard](https://img.shields.io/badge/Open_Live_Dashboard-NIFTY_50_Momentum-10b981?style=for-the-badge)](https://chau-v.github.io/india-stock-momentum-dashboard/)

**Direct Link:** [https://chau-v.github.io/india-stock-momentum-dashboard/](https://chau-v.github.io/india-stock-momentum-dashboard/)

An interactive NSE NIFTY 50 momentum screener and dashboard powered by Python, `yfinance`, and Indian market momentum / technical analysis scripts.

---

## Features

* **1–99 Relative Strength (RS) Ratings:** Weighted 3M / 6M / 9M / 12M returns (`40% / 20% / 20% / 20%`) ranked across all 50 NIFTY 50 constituents.
* **Momentum Signals:** Detects momentum bursts (`+4%+` out of a quiet base on rising volume), episodic pivots, and RS leaders near 52-week highs.
* **Market Regime & Indicators:** Tracks NIFTY market regime (`Confirmed uptrend`, `Pressure`, `Rally`, `Correction`), India VIX, Wilder `RSI(14)`, `50/200 DMA` status, and 20-day average turnover (`₹ Cr`).
* **Interactive Dashboard:** Animated KPIs, sector average RS breakdown, sortable/filterable screener table, and 60-day sparkline trends.
* **Cloud Auto-Updates:** Automatically refreshes and redeploys to GitHub Pages **every 15 minutes during NSE market hours (09:15–15:45 IST, Monday–Friday)** via GitHub Actions, plus on-demand via **Actions → Run workflow**.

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
* **Interactive Jupyter Notebook:** Open `nifty50_momentum_lab.ipynb`.

---

_Built by Chau using Python, Pandas, yfinance, Tailwind CSS & JavaScript. Served using GitHub Actions / Pages & Streamlit · Delayed Market Data · Educational analysis only — not SEBI-registered investment advice._
