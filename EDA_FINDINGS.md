# Exploratory Data Analysis (EDA) & Modeling Findings — India EV Growth Forecasting System

**Project Directory:** `C:/Users/samar/MachineLearning/Forecasting_Chargers_EV`  
**Primary Analysis Notebook:** [ev_timeseries_forecasting.ipynb](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/ev_timeseries_forecasting.ipynb)  
**Serving Dashboard:** [app.py](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/app.py)  
**Scope Note:** Per the EV-only forecasting mandate, the active pipeline models **EV registrations (`flow`) and cumulative EV stock exclusively** across **All India + all 36 States/UTs** (`2014-01` to `2035-12`). Static/annual charger benchmarks (`EV-Charger/`, `charging_infra_raw/`, `BESCOM`, `Hyderabad`) are omitted from modeling and summarized only for dataset context.

---

## 1. Dataset Inventory & Geography Ladder

A recursive scan of `./Datasets/` discovered **213 EV / vehicle-registration tabular files** across `EV-Vehicle/`, `opencity_ev_data/`, `vahan/`, and `vahan_raw_data/`.

| Dataset | Role | Shape | Date Coverage | Nulls / Quality Notes |
|---|---|---|---|---|
| [EV Sales Data.xlsx](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/Datasets/EV-Vehicle/EV%20Sales%20Data.xlsx) (`evdb_statewise`) | **Primary National & State Monthly EV Panel** | `121,487 × 36` | `2014-01` – `2026-05` (**149 consecutive months**, 0 gaps) | `15` exact duplicate rows removed (including 1 duplicated Nagaland Mar-2024 BOV unit: `8,810,477 → 8,810,476`); `PURE EV`, `PLUG-IN HYBRID EV`, `STRONG HYBRID EV` are `NaN` in `96,845` pre-Mar-2024 rows (structural zeros). |
| [ev_rto_bov_yearly.csv](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/Datasets/vahan/ev_rto_bov_yearly.csv) | **All-India RTO Yearly BOV History** | `1,372 × 20` | `2014` – `2026` (**13 annual points**) | `ELECTRIC(BOV)` only (`6,376,032` for 2014–2026 + `53,694` pre-2014 = `6,429,726` cumulative as of `2026-12-11`). |
| [ev_rto_bov_master.csv](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/Datasets/vahan/ev_rto_bov_master.csv) | **All-India RTO Cumulative BOV Snapshot** | `1,372 × 11` | Cumulative as of `2026-12-11` | `ELECTRIC(BOV)` only: `two_wheeler` (`3,007,161`) + `three_wheeler` (`3,069,971`) + `four_wheeler` (`309,793`) + `bus` (`13,105`) = `6,400,030`; plus `others` (`29,696`) = **`6,429,726`**. |
| [ev_state_totals.csv](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/Datasets/vahan/ev_state_totals.csv) | **State Cumulative BOV Snapshot** | `36 × 27` | Cumulative as of `2026-12-11` | `ELECTRIC(BOV)` only (`6,429,726` across 36 States/UTs; includes Telangana = `309,215`). Excludes `PURE EV` (`~4.82M`). |
| [rto_district_mapping.csv](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/Datasets/vahan/rto_district_mapping.csv) | **RTO → District Lookup** | `1,372 × 6` | Static | `1,364/1,372` RTOs mapped across `725` state-district rows (`8` statewide units retained separately, `58,308` BOVs). |
| `opencity_ev_data/*RTO-wise*2021..2025.csv` | **5-City Monthly RTO Registrations** | `2,406 × 10` (filtered `ELECTRIC`) | `2021-01` – `2025-06` | Covers `45` metro RTOs (`Bengaluru, Chennai, Delhi, Kolkata, Mumbai`); `636,815` EVs (`7.23%` of national total). |
| `vahan_raw_data/vahan_fuel_2023..2026.xlsx` | **Annual 4W Vahan Fuel Cross-Check** | `4` workbooks | `2023` – `2026` | Confirms 4W `ELECTRIC(BOV)` totals (`80,107` → `73,220` → `53,168` → `12,963` YTD). |

### Geography Ladder Coverage (`geo_coverage.csv`)

| Level | Source | Time Freq | Entities | First Period | Last Period | Median NZ Periods | Total EVs | `% Entities >= 24M` | `% Nat Vol in >= 24M` |
|---|---|---|---:|---|---|---:|---:|---:|---:|
| Town | None available | N/A | 0 | N/A | N/A | 0 | 0 | 0.00% | 0.00% |
| RTO (5-City Subset) | `opencity_ev_data` | Monthly | 45 | `2021-01-01` | `2025-06-01` | 53 | 636,815 | 100.00% | 7.23% |
| RTO (All-India) | `vahan/ev_rto_bov_yearly` | Yearly (13 yrs) | 1,372 | `2014` | `2026` | 10 | 6,376,032 | 0.00% | 0.00% |
| District (All-India) | `vahan + rto_district_mapping` | Yearly (13 yrs) | 725 | `2014` | `2026` | 11 | 6,318,652 | 0.00% | 0.00% |
| **State (PRIMARY)** | `EV Sales Data.xlsx` | **Monthly** | **36** | `2014-01-01` | `2026-05-01` | **128** | **8,810,477** *(raw)* | **88.89%** | **99.86%** |

- **Primary Analysis Level Decision:** **`State` (Monthly)** is the finest valid granularity meeting the `>= 60%` national-volume threshold (`99.86%` of national EV volume sits in the `32/36` states with `>= 24` monthly points). `vahan/` district mappings are exported to [district_shares.parquet](file:///C:/Users/samar/MachineLearning/Forecasting_Chargers_EV/artifacts/district_shares.parquet) (`725` rows) for share-based Streamlit drill-down.

---

## 2. Critical Data Taxonomy & Cross-Source Reconciliation

1. **Vahan March 2024 Fuel Taxonomy Split (`ELECTRIC(BOV)` → `PURE EV`):**
   - Before March 2024, battery-electric sales appeared under `ELECTRIC(BOV)`. Starting **March 2024**, Vahan split new EVs into `PURE EV` (`488,930` in 2024; `1,546,997` in 2025; `971,572` in Jan–May 2026 = **`3,007,499`**) plus `PLUG-IN HYBRID EV` (`108` total), alongside non-plug-in `STRONG HYBRID EV` (`197,592`) and `SOLAR` (`833`).
   - Using **`ev_registrations = ELECTRIC(BOV) + PURE EV + PLUG-IN HYBRID EV`** recovers continuous EV growth (`1,525,182` in 2023 → `1,927,606` in 2024 → `2,250,455` in 2025), whereas `ELECTRIC(BOV)` alone shows a misleading drop (`1,525,182` → `1,438,645` raw / `1,438,644` dedup → `703,394`).
2. **Why Dataset Totals Differ (`8,810,476` vs. `6,429,726` vs. `6,400,030`):**
   - **Forecast Engine (`8,810,476`, as of `2026-05-01`):** Deduplicated `EV Sales Data.xlsx` summing **`ELECTRIC(BOV)` (`5,802,869`) + `PURE EV` (`3,007,499`) + `PLUG-IN HYBRID EV` (`108`)** across all 5 vehicle categories (incl. `Others = 35,728`).
   - **VAHAN Snapshot (`6,429,726`, as of `2026-12-11`):** `Datasets/vahan/ev_state_totals.csv` and `ev_rto_bov_master.csv` queried **`ELECTRIC(BOV)` only**, intentionally excluding `~4.82M` `PURE EV`s (`Datasets/vahan/context.md`). Despite being **7 months newer**, it is `2,380,750` lower due to the omitted `PURE EV` fuel class (while adding `53,694` pre-2014 units, full Telangana `309,215` BOVs, and Jun–Dec 2026 `ELECTRIC(BOV)` sales).
   - **4-Class BOV Subset (`6,400,030`, as of `2026-12-11`):** Exact sum of `two_wheeler` (`3,007,161`) + `three_wheeler` (`3,069,971`) + `four_wheeler` (`309,793`) + `bus` (`13,105`) in `ev_rto_bov_master.csv` (`6,429,726 - 29,696 others`).
3. **Telangana Late Central Onboarding:** In `EV Sales Data.xlsx`, `Telangana` has only **1 monthly row (`2026-05 = 12,289` EVs)**, placing it in **Tier D** (`< 12` months) with a growth-analog forecast so bottom-up sums reconcile cleanly.

---

## 3. National & State Adoption Trends (`2014-01` – `2026-05`)

Across **149 consecutive months**, India recorded **8,810,476 EV registrations** out of **282,601,547 total vehicles** (**3.12% cumulative penetration**).

### 3.1 National Monthly Descriptive Statistics (`N = 149`)

| Metric | Mean | Std Dev | Min | Median (50%) | Max |
|---|---:|---:|---:|---:|---:|
| `ev_registrations` | 59,130.71 | 74,457.02 | 149.0 | 14,066.0 | 279,326.0 |
| `cumulative_stock` | 1,651,477.47 | 2,364,446.17 | 232.0 | 492,045.0 | 8,810,476.0 |
| `total_vehicles` | 1,896,654.68 | 439,202.10 | 242,392.0 | 1,862,734.0 | 4,025,838.0 |
| `ev_2w` (2-Wheelers) | 32,684.04 | 45,645.12 | 76.0 | 2,941.0 | 190,941.0 |
| `ev_3w` (3-Wheelers) | 22,717.01 | 24,163.81 | 0.0 | 10,543.0 | 88,270.0 |
| `ev_4w` (4-Wheelers) | 3,377.06 | 5,384.51 | 3.0 | 257.0 | 25,646.0 |
| `ev_bus` (Buses) | 112.81 | 153.35 | 0.0 | 33.0 | 578.0 |

### 3.2 Annual Adoption & Concentration
- **2020 COVID Shock → Post-2021 Surge:** Registrations moved `166,819` (2019) → `124,690` (2020, `-25.25%`) → `331,498` (2021) → `1,024,723` (2022) → `1,525,182` (2023) → `1,927,606` (2024) → `2,250,455` (2025, `8.04%` share) → `1,181,777` (Jan–May 2026, `9.27%` share; peaked at **`279,326`** EVs / `10.79%` share in Mar 2026).
- **Vehicle-Class Shift:** Cumulative mix is dominated by **2-Wheelers (`55.27%`, `4,869,922`)** and **3-Wheelers (`38.42%`, `3,384,835`)**, followed by **4-Wheelers (`5.71%`, `503,182`)**, **Others (`0.41%`, `35,728`)**, and **Bus (`0.19%`, `16,809`)**.
- **Geographic Concentration:** **Top 5 States = `51.97%`** (`Uttar Pradesh`: `1,646,199`; `Maharashtra`: `1,030,257`; `Karnataka`: `791,084`; `Tamil Nadu`: `603,305`; `Rajasthan`: `508,260`), while **Top 5 Districts = `13.01%`** across `725` mapped VAHAN districts.

---

## 4. Preprocessing, Stationarity, Feature Engineering & PCA

- **Preprocessed Panel (`panel_clean`):** `4,936 × 19` across **37 entities** (`All India` + `36` States/UTs) after trimming pre-launch zeros per entity, flagging rolling-MAD outliers (`5` on All India; preserved via outlier indicators), and selecting `log1p` (high-volume series) vs. `raw` (low-count series).
- **Stationarity (ADF & KPSS):**
  - `All India` Raw Level: `ADF p = 0.9959 (1.188)` / `KPSS p = 0.0100 (1.472)` → **Non-Stationary**.
  - `All India` `log1p.diff(1)`: `ADF p = 0.0078 (-3.507)` / `KPSS p = 0.1000 (0.109)` → **Stationary**.
  - State checks confirm raw non-stationarity across top states (`ADF p >= 0.985`, `KPSS p = 0.010`) with `log1p` first-differencing achieving stationarity in Maharashtra (`ADF p < 0.0001`, `KPSS p = 0.100`) and trend/borderline behavior in UP (`ADF p = 0.0662`) and Karnataka (`KPSS p = 0.0417`).
- **Seasonality:** Recurring peaks occur in **March** (fiscal year-end & subsidy deadlines) and **October–November** (festive season), supported by strong lag-12 ACF structure.
- **Lagged Features & Train/Test Split:** Lagging (`1, 2, 3, 6, 12`) and rolling windows (`3, 6, 12`) dropped `456` initial rows out of `4,787` state-month rows, leaving **`4,331` usable rows across `35` states** (`39` base features + train-only target-encoded `state_te` = **`40` features**). Chronological holdout (`2024-12-01` → `2026-05-01`, **18 months**) gives **`3,701` train rows** and **`630` test rows** (`4` limited-eval entities: `Telangana`, `Ladakh`, `Lakshadweep`, `Sikkim`).
- **PCA Verdict:** `40` standardized features compress to **`16` PCs (`95.43%` variance explained)**, but **PCA HURT overall** (**Mean Full wMAPE = `23.95%` vs. PCA = `49.53%`**) because projecting `lag_12` and calendar flags onto linear combinations blurs sharp tree/linear split thresholds.

---

## 5. Model Benchmark (22 Variants) & Optuna Tuning

Evaluated with **recursive multi-step forecasting** on the `18`-month test window (`21` benchmark entities):

| Rank | Model | Feature Set | Pooled wMAPE (%) | All-India wMAPE (%) | MAE | RMSE | R² | MASE | Stock Err (%) |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| **1** | **Ensemble (Top-3 Mean)** | Ensemble | **15.66** | **10.12** | **2,934** | **6,064** | **0.979** | 3.03 | +6.67 |
| **2** | Ensemble (Top-3 Median) | Ensemble | 16.09 | 10.17 | 3,015 | 6,189 | 0.978 | 3.05 | +6.43 |
| **3** | Prophet (Optuna Tuned) | Tuned | 16.14 | 10.55 | 3,024 | 6,349 | 0.977 | 3.16 | +7.24 |
| **4** | ETS (Holt-Winters) | Series | 16.31 | 10.99 | 3,057 | 6,461 | 0.976 | 3.29 | +7.82 |
| **5** | Prophet | Series | 16.82 | 11.45 | 3,152 | 6,684 | 0.974 | 3.43 | +8.47 |
| **6** | LightGBM (Optuna Tuned) | Tuned | 18.23 | **9.81** | 3,416 | 6,663 | 0.975 | 2.94 | +4.68 |
| **7** | Drift | Series | 18.56 | 12.77 | 3,478 | 7,585 | 0.967 | 3.83 | +3.73 |
| **8** | Naive | Series | 19.12 | 14.07 | 3,583 | 8,725 | 0.956 | 4.21 | -3.33 |
| **9** | LightGBM (Global, Full) | Full | 19.29 | 11.02 | 3,614 | 7,029 | 0.972 | 3.30 | +8.19 |
| **10** | ETS (Optuna Tuned) | Tuned | 19.35 | 13.26 | 3,626 | 7,586 | 0.967 | 3.97 | +11.68 |
| **12** | XGBoost (Global, Full) | Full | 20.02 | **9.12** | 3,751 | 6,415 | 0.976 | **2.73** | +5.51 |
| **18** | SARIMA | Series | 29.27 | 32.60 | 5,484 | 15,582 | 0.861 | 9.76 | +20.57 |
| **20** | LSTM (Global, Sequence) | Sequence | 44.81 | 39.38 | 8,396 | 20,383 | 0.762 | 11.79 | +39.61 |

- **Optuna Tuning (`n_trials = 50`, expanding train CV only):**
  - `Prophet`: `16.82% → 16.14%` wMAPE (**+4.07%** improvement; `changepoint_prior_scale = 0.4894`, `seasonality_prior_scale = 0.1636`, `additive`).
  - `LightGBM`: `19.29% → 18.23%` wMAPE (**+5.47%** improvement; `259` trees, `max_depth = 4`, `num_leaves = 17`, `lr = 0.0627`).
  - `ETS`: `16.31% → 19.35%` wMAPE (`-18.63%` regression — single pooled Optuna params underperformed per-state auto ETS).
- **Winner vs. Baseline:** `Ensemble (Top-3 Mean)` improved pooled wMAPE by **+18.10%** over the `Naive` baseline (`19.12%` → `15.66%`).

### 5.1 Models Used Beneath Each Ensemble Technique
| Ensemble Technique | Stage | Models Combined Beneath the Hood | Aggregation Rule |
|---|---|---|---|
| **`Ensemble (Top-3 Mean)`** *(Rank #1)* | Benchmark (Sec. 9–12) | **`ETS (Holt-Winters)`** + **`Prophet`** + **`Drift`** | Equal-weight arithmetic mean (`np.mean`) |
| **`Ensemble (Top-3 Median)`** *(Rank #2)* | Benchmark (Sec. 9–12) | **`ETS (Holt-Winters)`** + **`Prophet`** + **`Drift`** | Coordinate-wise median (`np.median`) |
| **Per-Entity Top-2 Ensembles** (`All India` + `28` Tier A States) | Production (Sec. 13) | Top 2 per-entity backtest winners from **`ETS_Free`**, **`ETS_Damped`**, **`Theta`**, **Optuna-tuned `Prophet`**, and **`Global_ML` (Optuna-tuned `LightGBM`)** | Equal-weight mean (`top_k_use = 2`), then `85%` saturation cap |
| **Tree-Based Internal Ensembles** (`LightGBM`, `XGBoost`, `Random Forest`) | Benchmark & `Global_ML` (Sec. 9, 11, 13) | Pooled decision trees (`LGBMRegressor`: `259` tuned / `300` base trees; `XGBRegressor`: `300` trees; `RandomForestRegressor`: `200` trees) | Gradient boosting (`LightGBM`/`XGBoost`) or bagging (`Random Forest`) |

**Exact Tier-A & National Top-2 Ensemble Pairings (`state_metrics.csv`, 29 Ensembled Entities):**
- **`ETS_Damped + Prophet`** (`2`): `All India`, `Madhya Pradesh`
- **`ETS_Free + ETS_Damped` / `ETS_Damped + ETS_Free`** (`8`): `Karnataka`, `Tamil Nadu`, `Rajasthan`, `Odisha`, `West Bengal`, `Jharkhand`, `Chandigarh`, `Manipur`
- **`Prophet + ETS_Free`** (`4`): `Delhi`, `Kerala`, `Assam`, `Andhra Pradesh`
- **`Global_ML (Optuna LightGBM) + Theta`** (`5`): `Uttar Pradesh`, `Gujarat`, `Punjab`, `Tripura`, `Jammu and Kashmir`
- **`ETS_Damped + Global_ML (Optuna LightGBM)`** (`2`): `Maharashtra`, `Chhattisgarh`
- **`Theta + ETS_Damped`** (`3`): `Bihar`, `Goa`, `DNH and DD`
- **`Prophet + Theta` / `Theta + Prophet`** (`3`): `Uttarakhand`, `Puducherry`, `Himachal Pradesh`
- **`Global_ML (Optuna LightGBM) + Prophet`** (`2`): `Haryana`, `Meghalaya`
- *(Tier B `4` states, Tier C `3` UTs, and Tier D `Telangana` use a single model without ensembling.)*

---

## 6. Tiered All-State Forecasts (`2026-06` – `2035-12`)

All **36 States/UTs + All India** were forecasted across **115 months** in **`12.3s`** (`0` failures; hierarchical reconciliation max diff = **`1.1642e-10`**), applying an `85%` EV-share ceiling over a `4%/yr` projected total-vehicle market base.

### 6.1 Per-State Backtest Summary by Tier & Confidence
- **Tier A (`>= 60` mos, `28` states):** Median wMAPE = **`17.90%`**, Median MASE = `3.220` (`Kerala = 9.12%`, `Jharkhand = 9.16%`, `Uttar Pradesh = 16.02%`, `Maharashtra = 16.71%`, `Karnataka = 12.96%`, `Tamil Nadu = 12.83%`).
- **Tier B (`24–59` mos, `4` states):** Median wMAPE = **`37.15%`**, Median MASE = `3.229` (`Mizoram`, `Andaman & Nicobar Island`, `Arunachal Pradesh`, `Nagaland`).
- **Tier C (`12–23` mos, `3` UTs):** Median wMAPE = **`96.01%`**, Median MASE = `8.996` (`Ladakh = 100.71%`, `Lakshadweep = 67.37%`, `Sikkim = 96.01%`).
- **Tier D (`< 12` mos, `1` state):** `Telangana` (`1` active month) via national-scaled growth-analog (`Low` confidence).
- **Confidence Distribution (`37` entities):** `High = 21`, `Medium = 9`, `Low = 7`.

### 6.2 All-India Projected Milestones (`forecasts_state.parquet`)

| Year | Conservative Annual Flow | Base (`P50`) Annual Flow | Optimistic Annual Flow | Conservative Stock | **Base (`P50`) Stock** | Optimistic Stock |
|---:|---:|---:|---:|---:|---:|---:|
| **2025 *(Actual)*** | — | 2,250,455 | — | — | **7,628,699** | — |
| **2026 *(Jan–May Act.)*** | — | 1,181,777 | — | — | **8,810,476** | — |
| **2027** | 3,144,919 | 3,547,899 | 3,927,220 | 13,643,443 | **14,155,147** | 14,634,886 |
| **2028** | 3,474,257 | 4,118,489 | 4,724,586 | 17,117,701 | **18,273,636** | 19,359,472 |
| **2030** | 4,065,519 | 5,198,235 | 6,255,112 | 24,965,176 | **28,139,168** | 31,111,637 |
| **2032** | 4,745,191 | 6,209,951 | 7,559,844 | 34,077,862 | **40,060,937** | 45,630,949 |
| **2035** | 5,820,122 | 7,616,693 | 9,246,711 | 50,482,896 | **61,529,923** | 71,714,813 |

- **Top Projected States in 2035 (`Base` Stock):** `Tamil Nadu` (**6.97M**), `Karnataka` (**6.72M**), `Odisha` (**6.66M**), `Uttar Pradesh` (**5.92M**), and `Madhya Pradesh` (**4.58M**).
