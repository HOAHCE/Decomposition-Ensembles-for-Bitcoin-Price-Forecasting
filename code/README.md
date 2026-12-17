# Code

| File | Purpose |
| :--- | :--- |
| [`leakage_free_experiments.ipynb`](leakage_free_experiments.ipynb) | Main experiment of the revised article. Saved with the outputs of the published `reduced` run (Google Colab, Python 3.13, TensorFlow 2.21, CPU runtime). |
| [`prepare_data.py`](prepare_data.py) | `--raw`: builds `data/processed/` from `data/raw/`; `--check`: verifies that they agree. |
| [`descriptive_statistics.py`](descriptive_statistics.py) | Table 1 → `results/descriptive_statistics.csv`. |

## Notebook structure

| § | Step |
| :-- | :--- |
| 0 | Setup: clone the repository on Colab, install `arch` (and TensorFlow if missing), mount Google Drive. |
| 1 | `CONFIG` and `PROFILE` (`quick`, `reduced`, `full`). |
| 2 | Data: `data/processed/BTC_USD_daily_OHLCV_processed.csv`; the calendar must have no gaps; stationary OHLCV transforms of day *t* as exogenous inputs. |
| 3 | Table of every input and target and the latest observation it uses. |
| 4 | **Causal decomposition**: one STL/rSTL fit per origin on the last W = 730 days (cached). `leaky=True` rebuilds the v1.1.0 full-series STL for E0 only. |
| 5 | Sample construction, purged train/validation split (gap H = 28), deterministic benchmarks (RW, RW-drift, ARIMA by AIC per block, ARIMA of the causal trend anchor for the hybrid). |
| 6 | Learners (TCN, N-BEATS, GRU, LSTM) and the trainer: scalers fitted on training origins only, explicit validation block for early stopping. |
| 7 | **Leakage tests**: future perturbation (causal vs. full-series STL) and target-boundary assertions. The notebook stops if a test fails. |
| 8–10 | One (block, seed) run: direct baselines, component learners, Auto, AutoRecon, AutoH, EnsAvg, EnsWgt, ARIMA-LSTM hybrid; selections and weights are logged. |
| 11 | Loop over blocks × seeds with check-points. |
| 12 | Metrics per run (mean ± SD) and for seed-averaged forecasts, per block and pooled (RMSE, MAE, MAPE, R², Bias, DA, N). |
| 13 | Diebold–Mariano (Newey–West + HLN, Holm) on seed-averaged forecasts and per run; Model Confidence Set. |
| 14 | Directional accuracy vs. always-up, drift-sign and momentum rules; Pesaran–Timmermann test. |
| 15 | Seed-level Wilcoxon tests (supporting only). |
| 16 | **E0**: v1.1.0 full-series STL vs. causal STL with the same learners and block. |
| 17 | Optional sensitivity to the STL period, STL window and input window (`RUN_SENSITIVITY`). |
| 18 | Forecast-origin export (`forecasts_long.csv.gz`), leading models, figure. |
| 19 | Summary printout. |

## Model naming

| Code | Meaning |
| :--- | :--- |
| `RW`, `RW-drift` | Random walk without / with drift (drift = mean daily log return of the development sample) |
| `ARIMA` | ARIMA(p,1,q) with or without drift, chosen by AIC on the development sample of each block |
| `TCN(direct)`, `NBEATS(direct)`, `GRU(direct)` | Matched undecomposed learners |
| `<dec>-<arch>` | One architecture for all three components (`dec` = `STL` or `rSTL`) |
| `<dec>-Auto` | Per component, the architecture with the lowest validation RMSE of that component |
| `<dec>-AutoRecon`, `<dec>-AutoH` | Architecture combination with the lowest validation RMSE of the reconstructed log price, over the 28-step vector / per horizon |
| `<dec>-EnsAvg`, `<dec>-EnsWgt` | Equal-weight / inverse-validation-RMSE-weighted mean of the architectures' reconstructed forecasts |
| `<dec>-ARIMA-LSTM` | ARIMA of the causal trend anchor + LSTM for the seasonal and remainder components |
