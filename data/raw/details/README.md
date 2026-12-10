# Details Data

This folder contains the NOAA Storm Events details table as gzip-compressed CSV files (`.csv.gz`). Each row represents a reported storm event. The table includes event identifiers, event type, dates and times, state, damage information, and reported injuries and deaths, along with other event attributes.

The files currently cover data years 2015 through 2024. Filenames include the table name, data year, and version (for example, `StormEvents_details-ftp_v1.0_dYYYY_cNN.csv.gz`).

`notebooks/01_data_ingestion.ipynb` locates or downloads these files and records them in `data/processed/file_manifest.csv`. `notebooks/02_clean_and_merge.ipynb` uses the details table as its main event table and combines it with the locations and fatalities tables to produce cleaned data.

Source: [NOAA Storm Events Database](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/).
