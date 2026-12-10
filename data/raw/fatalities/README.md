# Fatalities Data

This folder contains the NOAA Storm Events fatality table as gzip-compressed CSV files (`.csv.gz`). Each record describes a fatality associated with a reported storm event, including the event identifier and available fatality details.

The files are downloaded or located by `notebooks/01_data_ingestion.ipynb`. Their filenames include the table name, data year, and version (for example, `StormEvents_fatalities-ftp_v1.0_dYYYY_cNN.csv.gz`). The ingestion notebook records discovered files in `data/processed/file_manifest.csv`, which is used by the cleaning workflow.

Source: [NOAA Storm Events Database](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/).
