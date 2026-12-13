# Wind power forecasting – Kelmarsh Turbine 2

Final project for the AI Intermediate course at ReDI School: forecasting the power output of a wind turbine one hour ahead from 10-minute SCADA data.

## Notebooks
- `src/load_kelmarsh_turbine1_2016.ipynb` – first exploration: Turbine 1, 2016.
- `src/load_kelmarsh_turbine2.ipynb` – main work on Turbine 2, 2016–2024: loading, cleaning, full 10-minute timeline, missing data, visualization and feature screening.

## Data split
| Set | Years |
|---|---|
| Train | 2016–2022 (from 4 May 2016) |
| Validation | 2023 |
| Test | 2024 |

## Data
Kelmarsh wind farm data, released by Cubico Sustainable Investments Ltd under CC-BY-4.0:
Plumley, C., & Takeuchi, R. (2025). Kelmarsh wind farm data [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.16807551

The data is **not** stored in this repository (about 7 GB). The notebook downloads the yearly zip files from Zenodo into `data/raw/` the first time it runs.

## Setup
```
pip install -r requirements.txt
```
