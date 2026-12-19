# Look-Ahead Bias in Decomposition–Ensemble Forecasting: A Leakage-Free Rolling-Origin Re-Evaluation of Multi-Horizon Bitcoin Price Forecasts

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22740176.svg)](https://doi.org/10.5281/zenodo.22740176)
[![DOI v2.0.0](https://zenodo.org/badge/DOI/10.5281/zenodo.25365114.svg)](https://doi.org/10.5281/zenodo.25365114)

Code, raw data and results supporting the revised article submitted to
**PeerJ Computer Science** (manuscript CS-2026:09:149124).

> **Version 2.0.0 (December 2026) is the version for the first revision.**
> It replaces the experiment of version 1.1.0, whose seasonal-trend
> decomposition was fitted on the complete series before the data were split
> and therefore used information from after each forecast origin. The v1.1.0
> notebook and results are kept, unchanged, in [`legacy_v1/`](legacy_v1/README.md)
> because the revised article quantifies their look-ahead bias (experiment E0).
> All versions share the concept DOI
> [10.5281/zenodo.22740176](https://doi.org/10.5281/zenodo.22740176), which
> always resolves to the latest version; version 2.0.0 is archived as
> [10.5281/zenodo.25365114](https://doi.org/10.5281/zenodo.25365114).
> Changes are listed in [`CHANGELOG.md`](CHANGELOG.md).

**Authors:** Hoa Tran Thai<sup>1,\*</sup>, Thanh Manh Le<sup>2</sup>,
Cuong H. Nguyen-Dinh<sup>3,\*</sup>

1. University of Economics, Hue University, Hue, Viet Nam
2. University of Sciences, Hue University, Hue, Viet Nam
3. University of Finance and Marketing, Ho Chi Minh City, Viet Nam

\* Corresponding authors: Hoa Tran Thai (tranthaihoa@hueuni.edu.vn),
Cuong H. Nguyen-Dinh (cuongndh@ufm.edu.vn)

## 1. Description

The study re-evaluates a decomposition–ensemble framework for forecasting the
daily Bitcoin closing price 1, 7, 14 and 28 days ahead under a strictly causal
protocol:

1. **Causal decomposition.** At every forecast origin *t*, STL or robust STL
   (period 30 days) is fitted only on the 730 days that end at *t*. Model
   inputs, the trend anchor and the hybrid's ARIMA trend all come from these
   decompositions; no value after *t* is used.
2. **Purged development split.** Training and validation origins are separated
   by a gap of 28 days, so no training target overlaps a validation target.
   Input and target scalers are fitted on the training origins only.
3. **Learners and combination rules.** TCN, N-BEATS and GRU forecast each
   component through a direct multi-horizon interface (one 60-day window → the
   28-day vector). Components are combined by Auto (component-wise validation
   selection), AutoRecon and AutoH (selection on the validation error of the
   reconstructed log price, for the full vector or per horizon), EnsAvg (equal
   weights) and EnsWgt (inverse validation error). The proposed model,
   STL-Auto, was fixed before any test result was seen.
4. **Rolling evaluation.** Four annual test blocks (June 2021 – June 2025)
   with an expanding development window; benchmarks are the driftless random
   walk, the random walk with drift, ARIMA (order and drift chosen by AIC per
   block), matched undecomposed TCN/N-BEATS/GRU models and STL-ARIMA-LSTM
   hybrids.
5. **Inference.** Diebold–Mariano tests with a Newey–West long-run variance
   (Bartlett, bandwidth h − 1), the Harvey–Leybourne–Newbold correction and
   Holm adjustment; the Model Confidence Set (α = 0.10, stationary bootstrap,
   fixed seed); per-run and seed-averaged results are reported separately.
6. **Leakage checks.** A future-perturbation test (every price after an origin
   is replaced and all inputs at that origin are rebuilt) and experiment E0,
   which re-runs the v1.1.0 full-series decomposition with the same learners.

### Main findings (pooled over the four test blocks; RMSE in USD, mean of three runs)

| Model | h = 1 | h = 7 | h = 14 | h = 28 |
| :--- | --: | --: | --: | --: |
| Random walk (no drift) | 1,492 | 3,701 | 5,265 | 7,907 |
| ARIMA(0,1,0) with drift | 1,492 | 3,696 | 5,243 | 7,820 |
| TCN (direct, undecomposed) | 1,504 | 3,777 | 5,510 | 8,151 |
| STL-EnsWgt | 2,019 | 4,220 | 5,911 | 8,608 |
| STL-Auto (pre-specified proposed model) | 2,534 | 4,345 | 6,062 | 8,621 |

With a causal decomposition no decomposition-based model is more accurate
than the random walk at any horizon. Look-ahead bias explains the large gains
reported in v1.1.0: in the 2024–25 block, the same STL-Auto pipeline fitted on
the full-series STL reaches RMSE 2,433 USD at 7 days and 83.7% directional
accuracy, against 6,233 USD and 54.0% with the causal STL (random walk:
5,122 USD).

## 2. Dataset information

| Property | Value |
| :--- | :--- |
| Source | Yahoo Finance, ticker `BTC-USD` (daily bars, UTC calendar days) |
| Period | 17 September 2014 – 11 June 2025 |
| Observations | 3,921 consecutive days; no missing values or duplicate dates (the notebook stops if a gap appears) |
| Variables | Open, High, Low, Close (USD) and Volume; **Close is the forecast target** |
| Test blocks | B1 2021-06-12–2022-06-11 · B2 2022-06-12–2023-06-11 · B3 2023-06-12–2024-06-11 · B4 2024-06-12–2025-06-11 |

Raw and processed files and the data dictionary are described in
[`data/README.md`](data/README.md). `python code/prepare_data.py --check`
confirms that the raw file reproduces the processed files exactly.

## 3. Code information

| File | Purpose |
| :--- | :--- |
| [`code/leakage_free_experiments.ipynb`](code/leakage_free_experiments.ipynb) | **Main experiment (v2).** Causal decomposition, leakage tests, learners, combination rules, benchmarks, metrics, DM, MCS, directional-accuracy tests, E0 and export. Saved with the outputs of the published run. |
| [`code/prepare_data.py`](code/prepare_data.py) | Builds the processed files from the raw `BTC-USD` file (`--raw`) or verifies them (`--check`). |
| [`code/descriptive_statistics.py`](code/descriptive_statistics.py) | Reproduces Table 1 (descriptive statistics and stationarity tests). |
| [`legacy_v1/`](legacy_v1/README.md) | The v1.1.0 notebook, scripts, tables, figures and results, unchanged. **Contains look-ahead bias; kept only for the E0 comparison.** |

Section-by-section notes are in [`code/README.md`](code/README.md).

## 4. Usage instructions

### 4.1 Google Colab (recommended)

Open `code/leakage_free_experiments.ipynb` in Colab, choose a GPU runtime and
*Run all*. The first cells clone this repository, install `arch` (and
TensorFlow if the runtime lacks it) and ask to mount Google Drive, where
outputs and check-points are kept (`MyDrive/paper14_revision/outputs_v2_<PROFILE>`),
so a disconnected session resumes where it stopped.

Set `PROFILE` in Section 1:

| Profile | Blocks × seeds | Use | Run time of the published run |
| :--- | :--- | :--- | :--- |
| `quick` | 2 short blocks × 2 seeds, 4 epochs | smoke test only; numbers are not comparable | ≈ 15 min (CPU) |
| `reduced` | 4 × 3 seeds (42–44) | **published results** | ≈ 4.2 h training + 1 h E0 on a Colab CPU runtime |
| `full` | 4 × 10 seeds (42–51) | extension | ≈ 3× `reduced` |

### 4.2 Local

```bash
git clone https://github.com/HOAHCE/Decomposition-Ensembles-for-Bitcoin-Price-Forecasting.git
cd Decomposition-Ensembles-for-Bitcoin-Price-Forecasting
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python code/prepare_data.py --check
PROFILE=quick jupyter nbconvert --to notebook --execute code/leakage_free_experiments.ipynb \
    --output-dir outputs --output quick_run.ipynb --ExecutePreprocessor.timeout=-1
```

Locally the outputs are written to `outputs_v2_<PROFILE>/` in the repository
root (not tracked by Git). The published outputs are in [`results/`](results/README.md).

**Expected agreement.** The benchmarks (random walks, ARIMA) and the causal
decompositions are deterministic. The deep models are seeded, but hardware and
library versions introduce small numerical differences.

## 5. Requirements

Python ≥ 3.10 (published run: Python 3.13, TensorFlow 2.21 on Google Colab),
`tensorflow`, `statsmodels` ≥ 0.14, `arch` ≥ 6.0, `numpy`, `pandas`, `scipy`,
`matplotlib`, `jupyter`/`nbconvert`. See [`requirements.txt`](requirements.txt).

## 6. Results

The published outputs of the `reduced` run are in [`results/`](results/README.md):
metrics per run and seed-averaged, per block and pooled; Diebold–Mariano tests;
Model Confidence Set p-values; directional-accuracy tests; the ARIMA
specification per block; Auto/AutoRecon/AutoH selections and EnsWgt weights;
the leakage-test log; the E0 comparison; and `forecasts_long.csv.gz`, every
forecast by block, model, seed, origin date and horizon.

## 7. Repository structure

```
.
├── README.md
├── code/
│   ├── leakage_free_experiments.ipynb   Main experiment (v2, outputs of the published run)
│   ├── prepare_data.py                  data/raw -> data/processed (or --check)
│   ├── descriptive_statistics.py        Table 1
│   └── README.md
├── data/                                Raw and processed data + data dictionary
├── results/                             Published v2 results (CSV, figures)
├── legacy_v1/                           v1.1.0 experiment, unchanged (look-ahead bias; E0 only)
├── docs/zenodo-archiving.md             Zenodo archive and how to add a version
├── requirements.txt
├── CHANGELOG.md · CITATION.cff · AUTHORS.md
└── LICENSE (MIT, code) · LICENSE-DATA.md (CC BY 4.0, data and results)
```

## 8. Citation

> Hoa Tran Thai, Thanh Manh Le, Cuong H. Nguyen-Dinh. Look-Ahead Bias in
> Decomposition–Ensemble Forecasting: A Leakage-Free Rolling-Origin
> Re-Evaluation of Multi-Horizon Bitcoin Price Forecasts. *PeerJ Computer
> Science* (under revision).

Code and data: Zenodo, version 2.0.0 DOI
[10.5281/zenodo.25365114](https://doi.org/10.5281/zenodo.25365114)
(concept DOI for all versions:
[10.5281/zenodo.22740176](https://doi.org/10.5281/zenodo.22740176)).
Machine-readable metadata are in [`CITATION.cff`](CITATION.cff).

Data source: Yahoo Finance, `BTC-USD` daily prices.

## 9. License and contributions

Source code: [MIT](LICENSE). Raw and processed data, results, tables and
figures: [CC BY 4.0](LICENSE-DATA.md). Bug reports and reproduction questions
are welcome as GitHub issues; please include your operating system, Python and
package versions and hardware.
