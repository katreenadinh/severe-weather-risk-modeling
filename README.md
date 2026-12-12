# Severe Weather Risk Modeling

Predicting which NOAA-reported storm events reach a **high-damage** level of property loss, using only information about the storm itself (type, location, month, duration, and size measurements).

## Demo Video

- [Project Walkthrough Video](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=eac10b32-c95c-4031-a31c-b51e0059b9c0)

## Key results

On held-out test years (2022 to 2024, 95,301 events, 3.4% high damage), gradient boosting reached an **average precision of 0.31**, against 0.14 for the best historical-rate baseline (type and state). The gain of 0.17 has a 95% interval of 0.15 to 0.20. At a cutoff chosen on 2020 to 2021 and then frozen, about 1 in 3 flagged events was high damage and 42% of high-damage events were flagged.

## Data

NOAA National Centers for Environmental Information, [Storm Events Database](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/): the details, locations, and fatalities files for 2015 to 2024. Seven storm types with usable coordinates are modeled: Thunderstorm Wind, Hail, Flash Flood, Flood, Marine Thunderstorm Wind, Tornado, and Heavy Rain.

## Method in brief

- **High damage** is property damage at or above the 97th percentile of 2015 to 2019 events ($100,000), in nominal dollars. Events with a blank damage field are excluded, not treated as zero.
- **Chronological split:** fit 2015 to 2019, validation 2020 to 2021, test 2022 to 2024.
- **Models:** logistic regression and gradient boosting, compared with two historical-rate baselines.
- **Checks:** episode-level bootstrap intervals, calibration, rare-event recall, errors by region and state, a leave-one-region-out test, and permutation feature importance.

## Repository layout

```
severe-weather-risk-modeling/
├── data/
│   ├── processed/
│   └── raw/
│       ├── details/
│       ├── fatalities/
│       └── locations/
├── notebooks/
├── presentation/
└── results/
    ├── figures/
    └── reporting/
```

## Running it

1. Open the notebooks in Google Colab and run them in order, 01 to 05. Each reads files the previous one saved.
2. The notebooks expect a Drive folder named `severe weather` with the NOAA `.csv.gz` files in `data/raw/details/`, `data/raw/locations/`, and `data/raw/fatalities/`.
3. The notebooks use paths like `data/processed/events_clean.csv`, so run them with the project root (the folder that holds `data/` and `results/`) as the working directory. In Colab, the first cell does this by moving into `MyDrive/severe weather`.
4. Random seed: 5565.

## Limitations

- NOAA counts reports, not storms, and damage amounts are often rough estimates (about 84% of positive amounts are rounded to one significant figure). Report counts and blank rates change across years and storm types.
- Damage is in nominal dollars, so the threshold is easier to reach in later years.
- Tornado path length and width come from post-storm damage surveys, so they would not be available for a real-time prediction.
- Heavy Rain (4 high-damage test events) and Marine Thunderstorm Wind (0) are too thin to judge.
- Feature importance describes what the model relies on, not what causes damage.