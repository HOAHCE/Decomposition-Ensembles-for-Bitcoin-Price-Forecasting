# Changelog

All versions are archived on Zenodo under the concept DOI
[10.5281/zenodo.22740176](https://doi.org/10.5281/zenodo.22740176), which always
resolves to the latest version.

## 2.0.0 — December 2026 (version for the first revision)

Zenodo DOI: to be added on deposit · GitHub release `v2.0.0`.
Accompanies the revised manuscript CS-2026:09:149124, now titled
*Look-Ahead Bias in Decomposition–Ensemble Forecasting: A Leakage-Free Rolling-Origin Re-Evaluation of Multi-Horizon Bitcoin Price Forecasts*.

### Why a major version
The reviewers showed that the v1.1.0 experiment was not causal: STL and robust
STL were fitted on the complete series before the split, scaling was estimated
before the validation block was set aside, target windows crossed the
training/validation boundary, the model tested with Diebold–Mariano was chosen
on the test set, and EnsWgt weights came from standardised component losses.
Version 2.0.0 rebuilds the experiment; its conclusions differ from v1.1.0.

### Experiment
- New notebook `code/leakage_free_experiments.ipynb` (saved with the outputs of
  the published run): causal STL/rSTL refitted at every forecast origin on the
  last 730 days; purged train/validation split (gap 28 days); scalers fitted on
  training origins only; explicit validation block for early stopping.
- Selection and weights use the validation error of the reconstructed log
  price; new rules AutoRecon and AutoH; every selection and weight is logged.
- Proposed model fixed in advance (STL-Auto); DM tests with Newey–West
  long-run variance, HLN correction and Holm adjustment; MCS with documented
  bootstrap settings and a fixed seed; per-run and seed-averaged results are
  reported separately.
- Four rolling annual test blocks (June 2021 – June 2025) with an expanding
  development window; driftless random walk added; ARIMA order and drift
  chosen by AIC per block.
- Directional-accuracy baselines (always-up, drift sign, momentum) and the
  Pesaran–Timmermann test; mean signed error (Bias) and N per horizon.
- Leakage tests (future perturbation, target-boundary assertions) and
  experiment E0 (full-series STL vs. causal STL).
- Forecast-origin-level export `forecasts_long.csv.gz`.

### Results
- `results/` now holds the v2 outputs. With a causal decomposition, no
  decomposition-based model is more accurate than the random walk at any
  horizon; ARIMA(0,1,0) with drift is the most accurate model pooled over the
  four blocks.

### Repository
- The v1.1.0 notebook, scripts, tables, figures and results moved unchanged to
  `legacy_v1/` (look-ahead bias; kept for E0).
- `data/README.md`: the full-series STL components file is marked descriptive
  only; the v2 block design is documented.
- Affiliation of the third author corrected to Ho Chi Minh City; both
  corresponding authors listed consistently.

## 1.1.0 — 7 October 2026 (version for review)

[10.5281/zenodo.23202090](https://doi.org/10.5281/zenodo.23202090) · GitHub
release [`v1.1.0`](https://github.com/HOAHCE/Decomposition-Ensembles-for-Bitcoin-Price-Forecasting/releases/tag/v1.1.0).
This version supersedes 1.0.0 and is the one that accompanies the PeerJ
Computer Science submission. No computation was changed: the computed results
are identical to version 1.0.0.

### Language
- The experiment notebook `code/decomposition_ensemble_experiments.ipynb` is
  entirely in English: markdown text, code comments, docstrings, printed
  messages, table headers and plot labels, including the stored outputs. In
  version 1.0.0 the comments and text were still in Vietnamese.

### Documentation
- `README.md` rewritten with the sections requested by the journal: title,
  description, dataset information, code information, usage instructions,
  requirements, methodology, citations, and license and contribution
  guidelines.
- `data/README.md` (data dictionary), `code/README.md`, `results/README.md`,
  `tables/README.md` and `figures/README.md` updated.

### Data
- Raw data kept in `data/raw/` (Yahoo Finance `BTC-USD` data, unmodified from
  the file used in the study).
- Processed data added in `data/processed/`: the curated OHLCV series with the
  development/test split, and the log inputs with STL and robust STL components.

### Code
- Notebook paths made repository-relative (Google Colab still supported) and a
  `QUICK_MODE` switch added for a short end-to-end test.
- New scripts: `prepare_data.py` (raw → processed data, with `--check`),
  `descriptive_statistics.py` (Table 1), `verify_tables.py` (checks Tables 1
  and 3–7) and `make_figures.py` (Figures 2–5).

### Results, tables and figures
- Tables 1–7 added as PeerJ-format `.docx` files with Markdown renderings, and
  Figure 5 added.
- Table 3: STL-ARIMA-LSTM at h = 14 corrected from 3,250 to 3,249 (rounding of
  3,249.4973).
- `results/*.csv` re-exported with English column names (values unchanged);
  `results/descriptive_statistics.csv` added.

### Metadata
- Title aligned with the article; all three authors listed with their
  affiliations; corresponding-author email corrected to cuongndh@ufm.edu.vn.
- Zenodo DOI recorded in `README.md`, `CITATION.cff` and `LICENSE-DATA.md`.

## 1.0.0 — September 2026 (superseded)

10.5281/zenodo.22740177. Initial
snapshot: experiment notebook with Vietnamese comments, raw data, extracted
result CSVs, Figures 1–4 and Table 3. **Superseded by version 1.1.0; please do
not use it for review.**
