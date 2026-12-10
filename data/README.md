# Data Directory

To keep this repository lightweight and fast to clone, raw and processed dataset files are not committed to GitHub. **No manual download is required**—the notebooks automatically fetch, process, and save the data when executed.

## Data Sources & Storage
* **Automated Storage Location:** [Google Drive Folder](https://drive.google.com/drive/folders/1HsPDUGFgF1clbIq4TkIDaKc2_f6AbKNk?usp=drive_link) (mounted/fetched automatically inside the notebooks)
* **Original Source:** [NOAA Storm Events Database](https://www.ncei.noaa.gov/access/storm-events-database/)

## Automated Directory Layout
When you run the notebooks, the pipeline automatically populates and reads from the following folder structure:
```text
data/
├── raw/
│   └── [raw_filename.csv]          # Fetched by notebooks/01_data_ingestion.ipynb
└── processed/
    └── events_clean.csv            # Written by notebooks/02_clean_and_merge.ipynb
```

