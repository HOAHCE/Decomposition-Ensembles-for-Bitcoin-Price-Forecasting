# Legacy v1.1.0 experiment — contains look-ahead bias

This folder keeps, **unchanged**, the notebook, scripts, tables, figures and
result files of version 1.1.0 (Zenodo 10.5281/zenodo.23202090), the version
first submitted to PeerJ Computer Science.

**Do not use these results.** In that notebook, STL and robust STL were fitted
on the complete log-price series before the development/test split
(Section 3, `decompose`). STL smoothing is two-sided, so the trend anchor and
the component windows at a forecast origin depended on later prices. In
addition, scaling parameters were estimated before the validation block was
set aside, adjacent 28-day target windows crossed the training/validation
boundary, the model tested with Diebold–Mariano was chosen by test RMSE, and
EnsWgt weights came from standardised component losses.

The files are kept because the revised article measures the effect of the
look-ahead (experiment E0 in `../code/leakage_free_experiments.ipynb`): with
the same learners and test block, the full-series STL reduces the 7-day RMSE of
STL-Auto from 6,233 to 2,433 USD and raises its 7-day directional accuracy from
54.0% to 83.7%.

The scripts in `code/` expect the original v1.1.0 layout (`results/`,
`tables/`, `figures/` at the repository root). To run them, check out the
`v1.1.0` tag:

```bash
git checkout v1.1.0
```
