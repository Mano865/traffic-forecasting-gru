# Evaluating Traffic forecasting with a GRU

[Setup](README.md) · [Implementation](../notebooks/traffic_forecasting_gru.ipynb)

## Interpretation

Standardization precedes the split, so later observations influence the scale. Fit on the training prefix only for a prospective evaluation. A window spans 24 hours only for regular hourly data.

## Verification checklist

- Check timestamp spacing
- Hold out the latest interval
- Compare with last observed count
- Calculate MAE and RMSE in vehicles

## Run record

Keep a separate record for each experiment. Use the same split and preprocessing for any baseline comparison.

| Evidence | What to save |
| --- | --- |
| Source | Git revision, data revision and row or file counts |
| Environment | Python version, accelerator and output of `python -m pip freeze` |
| Protocol | Seed, split membership, transformations, settings and selection rule |
| Result | Metric definition, sample count, aggregate and failure cases |
| Reuse | Model and preprocessing artifacts from the same run |

Stored notebook output is historical. A new run must establish its own results.
