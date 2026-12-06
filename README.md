# EV & Charging Infrastructure Time-Series Forecasting

End-to-end, leakage-free forecasting notebook (`ev_timeseries_forecasting.ipynb`, `SEED = 42`) for India EV registrations and EV charging station growth using `./Datasets/`.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Open `ev_timeseries_forecasting.ipynb` in Jupyter / VS Code and click **Restart & Run All** (or run `python -m nbconvert --to notebook --execute --inplace ev_timeseries_forecasting.ipynb`).

## Key Data Assumptions
- **EV Registrations**: Uses `EV-Vehicle/EV Sales Data.xlsx` (149 consecutive months, Jan 2014–May 2026), unifying `ELECTRIC(BOV) + PURE EV + PLUG-IN HYBRID EV` to correct Vahan's March 2024 taxonomy split.
- **Charging Stations**: National registries (`india_ev_charging_raw.csv`, `bee_state_level_benchmarks.csv`) lack timestamps (static snapshots), so longitudinal modeling uses Hyderabad's 4 annual points (2021–2024) with low-parameter trend models (skipping seasonal/ML/LSTM methods requiring >=30 points) alongside a national EV-to-charger infrastructure gap projection.
