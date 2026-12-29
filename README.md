# Traffic forecasting with a GRU

Forecast the next vehicle count at one junction from 24 consecutive observations and calendar features.

[Open the notebook](notebooks/traffic_forecasting_gru.ipynb) · [Setup and workflow](docs/README.md) · [Evaluation](docs/evaluation.md) · [License](LICENSE)

## How it works

The notebook takes the first junction series, combines vehicle count with year, month, day and hour, then builds overlapping windows. The target is the first feature immediately after each window. The split retains row order.

```mermaid
flowchart TD
    N0["Junction observations"]
    N0 --> N1["Calendar features and vehicle count"]
    N1 --> N2["Standardization"]
    N2 --> N3["24-row windows"]
    N3 --> N4["GRU with 32 units"]
    N4 --> N5["Next vehicle count"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N5 result
```

## Start here

Supply `traffic.csv` with DateTime, Junction and Vehicles. Sort by time within each junction and check for gaps. The CSV is external.

From the repository root, follow the [environment instructions](docs/README.md) before running the notebook. Train the network before reloading `Traffic_Prediction.h5`. Compare predictions to the matching next rows in the series.

## Reading the results

Standardization precedes the split, so later observations influence the scale. Fit on the training prefix only for a prospective evaluation. A window spans 24 hours only for regular hourly data.
