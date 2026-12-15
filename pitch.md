# Pitch: India EV Growth Forecasting Engine

**Project:** India Electric Vehicle (EV) Growth Forecasting System ([ev_timeseries_forecasting.ipynb](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/ev_timeseries_forecasting.ipynb) & [app.py](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/app.py))  
**Scope:** Monthly EV Registrations (`Flow`) & Cumulative Fleet (`Stock`) for **All India + all 36 States/UTs** through **December 2035**

---

## Executive Pitch

India's EV transition is accelerating rapidly—scaling from **2,392** registrations in 2014 to **2,250,455** in 2025 and **8,810,476** cumulative EVs through May 2026 (`10.79%` monthly market-share peak in March 2026). Yet standard VAHAN snapshots often misrepresent this trajectory because of VAHAN's March 2024 `ELECTRIC(BOV)` → `PURE EV` taxonomy split, missing state histories (such as Telangana's 2026 central portal migration), and thin data in smaller Union Territories.

This forecasting engine provides an **end-to-end, reproducible (`SEED = 42`), leakage-free pipeline** that unifies fragmented VAHAN EV fuel classes, benchmarks **22 statistical, classical, deep-learning, and gradient-boosted models** under honest multi-step evaluation, tunes top families with **Optuna**, forecasts **every single State/UT** via a data-depth-aware **Tier A–D framework**, enforces exact **hierarchical reconciliation** to All India, and serves instant scenario analytics (`2027–2035`) through a precomputed **Streamlit + Plotly** dashboard.

### Headline Numbers
- **Historical Base (`2014-01` to `2026-05`):** **8,810,476** EVs across **149 consecutive months** (`282,601,547` total vehicles; `3.12%` cumulative EV penetration).
- **Benchmark Winner (`18-month` holdout, `2024-12` → `2026-05`):** **Ensemble (Top-3 Mean)** combining **`ETS (Holt-Winters)` + `Prophet` + `Drift`** — **Pooled wMAPE = `15.66%`**, **All-India wMAPE = `10.12%`**, **RMSE = `6,064.1`**, **R² = `0.9789`**, **+18.10% wMAPE improvement over Naive (`19.12%`)**.
- **Base (`P50`) Stock Trajectory:** **`8.81M`** (May 2026) → **`14.16M`** (Dec 2027) → **`28.14M`** (Dec 2030; `24.97M–31.11M` range) → **`61.53M`** (Dec 2035; `50.48M–71.71M` range).
- **Operational Coverage:** Forecasts all **36 States/UTs + All India** in **`12.3s`** with **0 runtime failures** and exact bottom-up reconciliation (`max |sum(states) - All India| = 1.16e-10`).

### Models Beneath Every Ensemble Technique
- **Benchmark `Ensemble (Top-3 Mean)` & `Ensemble (Top-3 Median)`:** Equal-weight mean / coordinate-wise median of **`ETS (Holt-Winters)`**, **`Prophet`**, and **`Drift`**.
- **Production Tier-A / National Per-Entity Ensembles (`Top-2 Mean`):** For **`All India`** and each of the **`28` Tier A states**, the backtest ranks 5 candidates (`ETS_Free`, `ETS_Damped`, `Theta`, Optuna-tuned `Prophet`, and `Global_ML` = **Optuna-tuned `LightGBM`**) and averages the top 2 (e.g., `All India`: `ETS_Damped + Prophet`; `Uttar Pradesh`: `LightGBM + Theta`; `Maharashtra`: `ETS_Damped + LightGBM`; `Karnataka` & `Tamil Nadu`: `ETS_Free + ETS_Damped`).
- **Tree-Based Internal Ensembles (Global ML):** `LightGBM` (`259` tuned / `300` base trees), `XGBoost` (`300` trees), and `Random Forest` (`200` trees) trained on the pooled lagged panel.

---

## Pros (Strengths Verified in Notebook Analysis)

1. **Fixes VAHAN's March 2024 Fuel-Taxonomy Break**
   - Unifies `ELECTRIC(BOV) (5,802,869) + PURE EV (3,007,499) + PLUG-IN HYBRID EV (108)` after deduplicating `15` raw duplicate rows, avoiding the fake post-2024 crash seen in `ELECTRIC(BOV)`-only exports (`6,429,726` as of `2026-12-11` / `6,400,030` across 2W–Bus).
2. **Empirically Justified Geography Selection (`State`, Monthly)**
   - Coverage audit across `213` EV files proves metro monthly RTO files cover only `7.23%` of national EVs (`45` RTOs) and all-India RTO/district data (`1,372` RTOs / `725` mapped districts) is annual (`13` points max). State-level monthly data puts **`99.86%` of national EV volume** in states with `>= 24` active months (`32/36` states), while preserving `vahan` district weights in `district_shares.parquet` for drill-down.
3. **Strict Anti-Leakage & Honest Multi-Step Benchmarking**
   - Chronological split (`2024-12-01` cutoff), `shift`-only lag/rolling features (`39` + target-encoded state ID = `40` features), train-only scalers/PCA, train-only expanding-window Optuna CV (`n_trials = 50`), and **recursive multi-step** evaluation over `18` unseen months.
4. **Scientific Ablation Transparency (PCA vs. Full Features)**
   - Formally compared `16` PCA components (`95.43%` variance) against all `40` engineered features and discarded PCA in production after proving PCA hurt accuracy across global models (**Mean Full wMAPE = `23.95%` vs. PCA = `49.53%`**) by blurring sharp `lag_12` and calendar thresholds.
5. **Resilient Tiered Modeling & Decision-Ready Uncertainty**
   - Adapts model complexity to history length: **Tier A (`>= 60` mos, `28` states, median wMAPE `17.90%`)**, **Tier B (`24–59` mos, `4` states, `37.15%`)**, **Tier C (`12–23` mos, `3` UTs, `96.01%`)**, and **Tier D (`< 12` mos, Telangana growth-analog)**.
   - Ships `80%`/`95%` intervals, `Conservative / Base / Optimistic` scenarios, smooth `85%` EV-penetration saturation capping, and explicit `High (21) / Medium (9) / Low (7)` confidence flags.
6. **Instant Dashboard Delivery (`app.py`)**
   - Separates heavy training (`ev_timeseries_forecasting.ipynb`) from serving (`./artifacts/*.parquet|json|csv`) so Streamlit renders interactive state/year/scenario views in seconds with zero runtime model fitting.

---

## Cons & Limitations (Gaps & Caveats Found in Analysis)

1. **Telangana Monthly History Gap (`Tier D`)**
   - In `EV Sales Data.xlsx`, `Telangana` has only **1 monthly record (`2026-05 = 12,289` EVs)** due to late central VAHAN onboarding (versus `309,215` cumulative BOVs in VAHAN yearly files). Its `NaN` backtest metrics and `Low` confidence flag reflect genuine data absence rather than validated predictive skill.
2. **High Percentage Error on Tiny/Volatile Series (`Tier C` & Outliers)**
   - Ultra-low-volume UTs (`Lakshadweep = 83`, `Ladakh = 98`, `Sikkim = 31` total EVs) exhibit high backtest error (**Tier C median wMAPE = `96.01%`**, `Ladakh = 100.71%`), and volatile Tier A states like `Manipur` (`64.18%`) and `West Bengal` (`50.86%`) remain `Low` confidence (`7` Low-confidence entities total).
3. **Residual Scale & Upward Bias Trade-Offs**
   - The winning `Ensemble (Top-3 Mean)` has a positive mean bias (`+1,250.1` EVs/month pooled; `+6.67%` cumulative test-stock overshoot) and `MASE = 3.032` (inflated because in-sample naive differences from low-volume 2014–2020 years are much smaller than 2024–2026 monthly swings). Moreover, global Optuna tuning degraded `ETS` (`16.31%` default → `19.35%` tuned wMAPE), showing single-hyperparameter sets cannot beat per-state defaults on heterogeneous curves.
4. **Long-Horizon (`9.6`-Year) Extrapolation Uncertainty**
   - Forecasting `115` months (`2026-06` → `2035-12`) far exceeds the `18`-month test horizon; post-2030 stock depends directly on the exogenous **`4%/yr` total-vehicle growth** and **`85%` EV ceiling** assumptions (`2035` scenario spread spans `50.48M` to `71.71M`).
5. **No Endogenous Policy, Price, or Charging-Infrastructure Feedback**
   - State-specific subsidy expiries (e.g., FAME-II transition / PM E-DRIVE), battery cost declines, and local charger density are excluded by current scope, so sudden policy cliffs create structural risk.
6. **District Drill-Down & Cross-File Reconciliation Caveats**
   - District views in `app.py` apply static `vahan` BOV-only 3-year shares (`y2023–y2025`, `1,364/1,372` mapped RTOs) atop `EV Sales Data.xlsx` state forecasts rather than forecasting monthly district time series directly. Cross-report comparisons must explicitly distinguish `All EVs (8,810,476, 2026-05)` from `ELECTRIC(BOV)-only VAHAN exports (6,429,726 / 6,400,030, 2026-12-11)`.

---

## Bottom Line

As a **national and Tier-A state planning engine (`28` major states, `99%+` of EV volume, `10.12%` All-India wMAPE, `R² = 0.979`)**, the system is production-grade, transparent, and honest about uncertainty. For **Tier C/D regions (`Telangana`, `Ladakh`, `Lakshadweep`, `Sikkim`) and post-2030 horizons**, outputs should be treated strictly as **directional scenario bands** until VAHAN exposes unified `PURE EV + BOV` monthly history at district level.
