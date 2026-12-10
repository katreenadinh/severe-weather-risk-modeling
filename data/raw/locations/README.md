# Locations Data

This folder contains the NOAA Storm Events locations table as gzip-compressed CSV files (`.csv.gz`). Records provide geographic location information associated with storm events, such as the reported location and available spatial details.

The files are downloaded or located by `notebooks/01_data_ingestion.ipynb`. Their filenames include the table name, data year, and version (for example, `StormEvents_locations-ftp_v1.0_dYYYY_cNN.csv.gz`). The ingestion notebook records discovered files in `data/processed/file_manifest.csv`, which is used by the cleaning workflow.

Source: [NOAA Storm Events Database](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/).
