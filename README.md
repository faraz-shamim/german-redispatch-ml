# Machine learning for German redispatch forecasting under data delays and distribution shift

A reproducible, pre-specified benchmark asking: **how do forecast accuracy and interval reliability change when historical redispatch data arrive late, and can delayed-feedback calibration restore reliability on a later period?**

## Design

- **Target:** daily directional redispatch volumes (2021-2024) from a pinned public author snapshot, joined with official electricity-market covariates.
- **Information-age limits:** each forecast only sees observations older than a set minimum age, to simulate realistic reporting delays.
- **Models:** M0 empirical seasonal distribution, M1 regularised ARX, M2 quantile LightGBM, M3 quantile GRU, M4 small quantile Transformer, with seeds and ensembles.
- **Calibration:** temporally separate model selection and uncertainty calibration, including delayed-feedback conformal calibration.
- **Evaluation:** proper scoring rules, interval coverage, paired statistical tests, delay sensitivity, extreme days, and selective forecasting.

The full plan is in [`PROTOCOL.md`](PROTOCOL.md) and data provenance is in [`DATA_SOURCES.md`](DATA_SOURCES.md).

## Repository layout

```
results/   scores, paired tests, sensitivity analyses, post-audit checks
tables/    main and supplementary tables (CSV, LaTeX)
figures/   design, model comparison, reliability, coverage and delay figures
```

## Citation

See [`citation.cff`](citation.cff). Authors: Faraz Shamim, Faris Shamim. Licence: MIT.
