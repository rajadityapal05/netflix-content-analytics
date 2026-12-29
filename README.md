# Netflix Content Analytics

A Python and Pandas project for exploring Netflix Movies and TV Shows. It downloads the titles dataset, cleans and standardizes the records, and produces summary CSV files for content type and rating analysis.

## Project objectives

- Explore the distribution of Movies and TV Shows.
- Prepare a consistent dataset by standardizing column names and handling missing text values.
- Review content by country, rating, and release year.
- Export reusable summary files for further analysis.

## Technology

- Python 3
- Pandas
- CSV datasets

## Repository structure

```text
netflix-content-analytics/
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   └── cleaned/
│       ├── netflix_titles_cleaned.csv
│       ├── content_type_summary.csv
│       └── rating_summary.csv
├── src/
│   ├── download_data.py
│   ├── prepare_data.py
│   └── analysis.py
├── .gitignore
├── README.md
└── requirements.txt
```

## Setup

Clone the repository:

```bash
git clone https://github.com/rajadityapal05/netflix-content-analytics.git
cd netflix-content-analytics
```

Create and activate a virtual environment (recommended):

**Windows**
```bash
python -m venv .venv
.venv\\Scripts\\activate
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependency:

```bash
pip install -r requirements.txt
```

## Run the project

Run these commands from the repository root, in order.

1. Download the source dataset (optional if the raw CSV is already present):

   ```bash
   python src/download_data.py
   ```

2. Clean and prepare the data:

   ```bash
   python src/prepare_data.py
   ```

3. Generate analysis summaries:

   ```bash
   python src/analysis.py
   ```

The scripts read and write files under `data/`. The analysis step prints title counts, the distribution of content types, top countries, top ratings, and recent release years. It also exports `content_type_summary.csv` and `rating_summary.csv` to `data/cleaned/`.

## Data preparation

The preparation script:
- normalizes column names to lowercase with underscores;
- fills missing text values with `Unknown`;
- parses `date_added` and `release_year` where possible;
- removes duplicate records using `show_id`.

## Dataset

The repository includes the raw Netflix titles CSV and a cleaned output CSV so the project can be explored without downloading the data again. The download script retrieves the source CSV from the URL configured in `src/download_data.py`.

Dataset fields include title ID, content type, title, director, cast, country, date added, release year, rating, duration, genres/categories, and description.

## Current scope and limitations

This repository reflects the implemented Python pipeline. The original SQL script files and Jupyter notebook in the source project were empty placeholders, so they have not been presented as completed analysis components here. The current analysis script prints exploratory summaries and exports two CSV summaries; it does not currently create charts or a dashboard.

The source dataset may contain missing or inconsistent values. The cleaning process applies basic standardization and duplicate removal, not a full data-quality audit.

## Possible future improvements

- Add SQL queries for genre, country, and release-year analysis.
- Add visualizations for content trends.
- Improve handling of multi-value country and genre fields.
- Add automated tests and data-quality checks.

## Author

**Raj Aditya Pal**

GitHub: [@rajadityapal05](https://github.com/rajadityapal05)
