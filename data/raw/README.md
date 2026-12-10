# Raw Data

This directory contains the original NOAA Storm Events data used by the project. The files are downloaded by `notebooks/01_data_ingestion.ipynb` from the project's shared Google Drive folder when they are not already present.

## Source

The data originates from the [NOAA National Centers for Environmental Information Storm Events Database](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/).

## Contents

The data is organized by table. Each file is a gzip-compressed CSV (`.csv.gz`) and includes a year and version in its filename.

- `details/` — storm event records and event attributes.
- `locations/` — location details associated with storm events.
- `fatalities/` — fatality records associated with storm events.

The ingestion notebook recognizes files named like `StormEvents_details-ftp_v1.0_dYYYY_cNN.csv.gz`, with the table name varying between `details`, `locations`, and `fatalities`.

## Use in the project

Run `notebooks/01_data_ingestion.ipynb` to locate or download the raw files. The notebook inventories the files and writes `data/processed/file_manifest.csv`; `notebooks/02_clean_and_merge.ipynb` uses that manifest to find the inputs for cleaning and merging.

Raw data is excluded from version control to keep the repository small. Do not edit the source files in place; derived or cleaned data belongs under `data/processed/`.
