# Running Traffic forecasting with a GRU

[Project overview](../README.md) · [Source notebook](../notebooks/traffic_forecasting_gru.ipynb) · [Evaluation guide](evaluation.md)

## Environment

Start in the repository root with a fresh Python environment. Python 3.11 is a suggested starting point. The [dependency list](../requirements.txt) comes from the imports and is not a tested lockfile.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# On macOS or Linux use: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyter lab notebooks/traffic_forecasting_gru.ipynb
```

Choose the kernel for that environment. Run `import os, sys; print(sys.executable, os.getcwd())` to check the interpreter and working directory. Relative paths below assume the kernel starts in `notebooks/`. Skip inline installers for packages already installed.

## Input contract

Supply `traffic.csv` with DateTime, Junction and Vehicles. Sort by time within each junction and check for gaps. The CSV is external.

## Notebook map

Cell positions count from 1 and include Markdown. Use the symbol names to navigate after inserting cells.

| Cell | Functions and classes |
| ---: | --- |
| 6 | `plot_distribution` |
| 8 | `split_by_junction` |
| 10 | `create_sequences` |

## Execution

The notebook takes the first junction series, combines vehicle count with year, month, day and hour, then builds overlapping windows. The target is the first feature immediately after each window. The split retains row order.

Train the network before reloading `Traffic_Prediction.h5`. Compare predictions to the matching next rows in the series.

```mermaid
flowchart TD
    N0["Check timestamp spacing"]
    N0 --> N1["Hold out the latest interval"]
    N1 --> N2["Compare with last observed count"]
    N2 --> N3["Calculate MAE and RMSE in vehicles"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N3 result
```

## Troubleshooting

If the kernel cannot import a dependency, compare its interpreter with `python -m pip --version` in the activated shell. If memory is limited, try a small representative subset first and record any changes to the run configuration. Restart the kernel before a full comparison.
