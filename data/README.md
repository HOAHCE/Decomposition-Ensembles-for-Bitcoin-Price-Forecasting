# Data

This folder holds the **raw** daily Bitcoin data, exactly as used in the study, and the
**processed** data used in every experiment of the study. The processing is
deterministic and is implemented in
[`../code/prepare_data.py`](../code/prepare_data.py); the experiment notebook
repeats the same steps internally, so both routes give identical series.

| Folder | Contents |
| :--- | :--- |
| [`raw/`](raw) | `BTC_USD_daily_2014-09-17_2025-06-11.csv` — the raw Yahoo Finance data, unmodified. |
| [`processed/`](processed) | The curated OHLCV series used as model input, and the log-transformed inputs with their STL/rSTL components. |

## Source

| Property | Value |
| :--- | :--- |
| Asset | Bitcoin, quoted in US dollars |
| Source | Yahoo Finance, ticker `BTC-USD`, daily bars (in the layout produced by the [`yfinance`](https://pypi.org/project/yfinance/) Python package) |
| Period | 17 September 2014 to 11 June 2025 (the full history Yahoo Finance provides for `BTC-USD` up to the cut-off) |
| Observations | 3,921 consecutive calendar days, no gaps, no duplicates, no missing values |
| Variables used | `Open`, `High`, `Low`, `Close` (USD) and `Volume` (USD) |

The underlying market prices are publicly available from Yahoo Finance; use of the
original quotes is subject to Yahoo's terms of service.

## Processing steps

1. Parse the timestamps (UTC), sort chronologically and drop duplicate dates.
2. Keep the five OHLCV columns; the `Dividends` and `Stock Splits` columns of the
   download are zero throughout and are discarded.
3. Keep rows with a positive closing price. The series has no missing values
   or calendar gaps; the v2 notebook checks this and stops if it ever changes
   (no interpolation is applied).
4. Log-transform the prices (`ln`) and the volume (`ln(1 + volume)`).
5. **Descriptive decomposition only.** `prepare_data.py` also decomposes the
   complete `ln(Close)` series with STL and rSTL (period 30 days) and stores the
   components in `BTC_USD_daily_log_STL_components.csv`. Because STL smoothing
   is two-sided, these full-series components use future observations and
   **must not be used as forecasting inputs**; the v2 experiment recomputes a
   causal decomposition at every forecast origin (see `code/README.md`, §4).
6. The v2 experiment evaluates four annual test blocks with an expanding
   development window:

| Block | Test period | Test days | Training origins | Validation origins |
| :--- | :--- | --: | :--- | :--- |
| B1 | 2021-06-12 to 2022-06-11 | 365 | 2016-09-15 to 2020-10-29 (1,506) | 2020-11-26 to 2021-05-14 (170) |
| B2 | 2022-06-12 to 2023-06-11 | 365 | 2016-09-15 to 2021-09-22 (1,834) | 2021-10-20 to 2022-05-14 (207) |
| B3 | 2023-06-12 to 2024-06-11 | 366 | 2016-09-15 to 2022-08-17 (2,163) | 2022-09-14 to 2023-05-14 (243) |
| B4 | 2024-06-12 to 2025-06-11 | 365 | 2016-09-15 to 2023-07-12 (2,492) | 2023-08-09 to 2024-05-14 (280) |

Training origins start on 2016-09-15, the first day with a full 730-day causal
STL window. A purge gap of 28 days separates training and validation origins,
and the last validation target falls on the day before the test block.

## Files

### `raw/BTC_USD_daily_2014-09-17_2025-06-11.csv` (raw data)

Daily `BTC-USD` bars from Yahoo Finance in the `yfinance` layout, one row per
day, 3,921 rows. The file is kept byte for byte as used in the study. Twenty-two
`Volume` values between 2021-01-11 and 2025-02-03 are stored in scientific
notation with six significant digits (for example `1.04105E+11`), as in the
file used for the experiments; they are read as numbers.

| Column | Type | Unit | Description |
| :--- | :--- | :--- | :--- |
| `Date` | timestamp (`YYYY-MM-DD 00:00:00+00:00`) | – | Trading day (UTC) |
| `Open` | float | USD | Opening price |
| `High` | float | USD | Highest price of the day |
| `Low` | float | USD | Lowest price of the day |
| `Close` | float | USD | Closing price (forecast target) |
| `Volume` | number | USD | Traded volume |
| `Dividends` | integer | – | Always 0 for a cryptocurrency; discarded |
| `Stock Splits` | integer | – | Always 0 for a cryptocurrency; discarded |

### `processed/BTC_USD_daily_OHLCV_processed.csv`

Cleaned daily OHLCV series, one row per day. **This is the input file of the
experiment notebook.** The `Open`–`Volume` values are identical to the raw
file.

| Column | Type | Unit | Description |
| :--- | :--- | :--- | :--- |
| `Date` | date (`YYYY-MM-DD`) | – | Trading day (UTC) |
| `Open` | float | USD | Opening price |
| `High` | float | USD | Highest price of the day |
| `Low` | float | USD | Lowest price of the day |
| `Close` | float | USD | Closing price (forecast target) |
| `Volume` | integer | USD | Traded volume |
| `Sample` | string | – | `development` or `test` for the v1.1.0 split (test = 2024-06-12 to 2025-06-11, block B4 of v2). The v2 notebook defines its four blocks by date and ignores this column. |

### `processed/BTC_USD_daily_log_STL_components.csv`

Log-transformed OHLCV variables and the **full-series** (two-sided) decomposition of
`ln(Close)`, kept for description and for the E0 comparison only — **not a valid
forecasting input** (it uses future observations). For each configuration, `trend + seasonal + remainder = log_close`.

| Column | Description |
| :--- | :--- |
| `Date` | Trading day (UTC) |
| `log_open`, `log_high`, `log_low`, `log_close` | Natural logarithm of the price columns |
| `log_volume` | `ln(1 + Volume)` |
| `STL_trend`, `STL_seasonal`, `STL_remainder` | STL components of `log_close` (period 30) |
| `rSTL_trend`, `rSTL_seasonal`, `rSTL_remainder` | Robust STL components of `log_close` (period 30) |
| `Sample` | `development` or `test` |

The components are computed on the full series, as in the v1.1.0 notebook. The v2
notebook does not read this file: it recomputes a causal STL at every forecast origin.

## Summary statistics

Reproduced by [`../code/descriptive_statistics.py`](../code/descriptive_statistics.py)
(Table 1 of the article):

| Series | Mean | SD | Min | Max | Skewness | Excess kurtosis | ADF p / KPSS p |
| :--- | --: | --: | --: | --: | --: | --: | :-: |
| Close (USD) | 22,699.39 | 26,408.69 | 178.10 | 111,673.28 | 1.364 | 1.095 | 0.973 / 0.010 |
| ln(Close) | 8.928 | 1.865 | 5.182 | 11.623 | -0.551 | -0.949 | 0.815 / 0.010 |
| Log return | 0.0014 | 0.0361 | -0.465 | 0.225 | -0.715 | 11.439 | 0.000 / 0.100 |

## Loading the data

```python
import pandas as pd

ohlcv = pd.read_csv("data/processed/BTC_USD_daily_OHLCV_processed.csv",
                    parse_dates=["Date"], index_col="Date")
comps = pd.read_csv("data/processed/BTC_USD_daily_log_STL_components.csv",
                    parse_dates=["Date"], index_col="Date")

b4 = ohlcv.loc["2024-06-12":"2025-06-11"]       # test block B4
stl_full = comps[["STL_trend", "STL_seasonal", "STL_remainder"]]  # descriptive only: two-sided
```

## Rebuilding and checking the processed files

```bash
# Verify the committed files: the raw file must clean to the processed OHLCV file
# exactly, and a fresh decomposition must match the stored components
python code/prepare_data.py --check

# Rebuild the processed files from the raw file (or from any yfinance-format
# download of BTC-USD)
python code/prepare_data.py --raw data/raw/BTC_USD_daily_2014-09-17_2025-06-11.csv
```

Yahoo Finance occasionally revises historical volumes, so a fresh download may
differ slightly from the series used in the study; the committed raw and
processed files are the exact data behind the published results.
