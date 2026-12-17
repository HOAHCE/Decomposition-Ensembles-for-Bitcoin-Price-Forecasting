# Results (v2.0.0, leakage-free re-evaluation)

Outputs of the published `reduced` run of
[`code/leakage_free_experiments.ipynb`](../code/leakage_free_experiments.ipynb):
four rolling annual test blocks (B1 2021-06-12 to 2022-06-11, B2 2022-06-12 to
2023-06-11, B3 2023-06-12 to 2024-06-11, B4 2024-06-12 to 2025-06-11), three
seeds (42, 43, 44), horizons h = 1, 7, 14, 28 days. The exact settings of the
run are in [`config.json`](config.json). The sensitivity grid was not run in
this profile (`RUN_SENSITIVITY: false`), so there is no `sensitivity.csv`.

`scope` is a test block (`B1` to `B4`) or `Pooled` (all four blocks). Prices
are in US dollars. RMSE, MAE and Bias are in USD; MAPE and DA are in percent.
Model checkpoints are not included.

## Summary tables (model × horizon)

Rows are the 24 models; columns are the horizons 1, 7, 14 and 28. Values are
seed means.

| File | Content |
|---|---|
| `RMSE_mean_{B1..B4,Pooled}.csv` | RMSE, mean over seeds |
| `RMSE_std_{B1..B4,Pooled}.csv` | RMSE, standard deviation over seeds |
| `MAPE_mean_{B1..B4,Pooled}.csv` | MAPE |
| `R2_mean_{B1..B4,Pooled}.csv` | R² |
| `Bias_mean_{B1..B4,Pooled}.csv` | Mean signed error (forecast minus actual) |
| `DA_mean_{B1..B4,Pooled}.csv` | Directional accuracy |
| `leading_model_per_horizon.csv` | Most accurate model per scope and horizon, its metrics, MCS membership and the random-walk RMSE |
| `rmse_by_block_and_horizon.png` | RMSE by block and horizon |

## Metrics in long form

| File | Content |
|---|---|
| `metrics_per_run.csv` | One row per scope, model, horizon and seed: N, RMSE, MAE, MAPE, R², Bias, DA |
| `metrics_seed_averaged.csv` | Metrics of the seed-averaged forecast |
| `metrics_mean_sd.csv` | Mean and standard deviation of the per-run metrics over seeds |
| `forecasts_long.csv.gz` | Every forecast: block, model, seed (−1 for deterministic models), origin date, horizon, target date, closing price at origin and target, forecast |

## Tests

| File | Content |
|---|---|
| `DM_tests.csv` | Diebold–Mariano tests of the proposed model (STL-Auto) against each comparator: Newey–West long-run variance, HLN correction, Holm-adjusted p (`p_holm`), count of runs significantly better or worse |
| `MCS.csv` | Model Confidence Set p-values and membership (size 0.10, 10,000 bootstrap replications, seed 2026) |
| `wilcoxon_seed.csv` | One-sided Wilcoxon test across seeds of the RMSE difference |
| `directional_accuracy.csv` | Share of up moves, DA of the naive baselines (always up, drift sign, momentum) and selected models, Pesaran–Timmermann test |

## Transparency logs

| File | Content |
|---|---|
| `selection_log.csv` | Component chosen by Auto, AutoRecon and AutoH, validation RMSE of the reconstructed log price, and EnsWgt weights, per block and seed |
| `arima_specification.csv` | ARIMA order and trend chosen by AIC per block and series |
| `training_log.csv` | Best epoch and epochs run per block, seed and network |
| `leakage_tests.csv` | Future-perturbation test: maximum change of the inputs at each sampled origin when the future is altered, for causal STL (always 0) and full-series STL |
| `E0_full_series_vs_causal_STL.csv` | Experiment E0 on block B4: RMSE and DA with full-series STL (look-ahead) and causal STL |

## Other

| File | Content |
|---|---|
| `descriptive_statistics.csv` | Table 1, produced by [`code/descriptive_statistics.py`](../code/descriptive_statistics.py) |
| `config.json` | Settings of the published run |
