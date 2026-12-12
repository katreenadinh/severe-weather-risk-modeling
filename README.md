# Severe Weather Risk Modeling

End-to-end severe weather risk modeling pipeline using NOAA Storm Events data (2015–2024).

## Project Video

- [Project Walkthrough Video](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=eac10b32-c95c-4031-a31c-b51e0059b9c0)

## Project Structure

```text
severe-weather-risk-modeling/
├── data/
│   ├── raw/
│   │   ├── details/
│   │   ├── locations/
│   │   └── fatalities/
│   └── processed/
├── models/
├── results/
└── notebooks/
```

## Notebook Pipeline

1. `01_data_ingestion.ipynb` — Restores raw NOAA `.csv.gz` files from Google Drive and creates `data/processed/file_manifest.csv`.
2. `02_clean_and_merge.ipynb` — Cleans and merges raw tables into `data/processed/events_clean.csv`.
3. `03_eda_and_reporting_bias.ipynb` — Explores event counts, damage, injuries, fatalities, and reporting bias; saves tables to `results/reporting/`.
4. `04_features_and_baselines.ipynb` — Builds features and baseline splits; saves `models/modeling_state.pkl`.
5. `05_modeling_and_evaluation.ipynb` — Trains and evaluates logistic regression and gradient boosting models; saves `models/predictions.csv` and `models/test_bootstrap.csv`.
6. `06_map_and_timeline.ipynb` — Generates `results/storm_dashboard.html`, `results/map_squares.csv`, and `results/summary_with_examples.csv`.

## How to Run
