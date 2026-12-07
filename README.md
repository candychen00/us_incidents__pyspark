# US Traffic Incidents – PySpark Project

This PySpark project loads the **US Accidents (2016 – March 2023)** dataset (~7.7 million rows), trims it down to a few key columns, and builds yearly summary tables: incident counts by year and state, severity mix, day vs. night, and the top 5 states each year. Each summary is written out as a CSV.

All the work is in [US_incidents_stats_cleaning.ipynb](US_incidents_stats_cleaning.ipynb).

<br>

## Tech Used

- **PySpark** (Spark SQL DataFrame API)
  - `groupBy` / `agg` / `count` for aggregation
  - `date_format` to derive year, month and date columns
  - **Window functions** (`Window.partitionBy`, `sum().over()`, `rank()`) for yearly totals, percentages and rankings
- **Databricks**: the notebook uses the built-in `spark` session and reads and writes files in a **Unity Catalog Volume** (`/Volumes/dev/us_incidents_db/volume/`)
- **Python 3.12**, managed with **uv** (`pyproject.toml`, `.python-version`)

<br>

## Input Data

Source: [US Accidents (2016 – 2023) on Kaggle](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents/data)

| File | Location |
|------|----------|
| `US_Accidents_March23.csv` | `/Volumes/dev/us_incidents_db/volume/US_Accidents_March23.csv` |

It is read with `header=True` and `inferSchema=True`.

<br>

## What the Notebook Does

### 1. Import Data
Loads the raw CSV into a Spark DataFrame.

### 2. Clean Data
Keeps only the columns used in the analysis:

| Column | Description |
|--------|-------------|
| `ID` | Unique incident ID |
| `Start_Time` | When the incident started |
| `State` | US state code |
| `Severity` | 1 (least) – 4 (most severe) |
| `Sunrise_Sunset` | `Day` or `Night` |

Then adds three columns derived from `Start_Time`: `year` (`yyyy`), `year_month` (`yyyy-MM`) and `date` (`yyyy-MM-dd`).

### 3. Stats
Builds five summary tables from the cleaned base DataFrame:

| Section | Logic |
|---------|-------|
| Incidents by Year | Count of incidents per year |
| Incidents by Year & State | Count of incidents per year and state |
| Severity by Year | Count per year and severity, plus the yearly total and the share of that total |
| Day/Night by Year | Count per year for `Day`, `Night` and `NULL`, plus the yearly total and the share of that total |
| Top States by Year | Ranks states by incident count within each year with `rank()` and keeps the top 5 |

<br>

## Output Data

All outputs are written as CSV with headers (`mode="overwrite"`) to `/Volumes/dev/us_incidents_db/volume/output/`:

| Output | Columns |
|--------|---------|
| `by_year.csv` | `year`, `incident_count` |
| `by_year_state.csv` | `year`, `State`, `incident_count` |
| `by_year_severity.csv` | `year`, `Severity`, `incident_count`, `yearly_total_incidents`, `percent_of_total` |
| `by_year_sunrise_set.csv` | `year`, `Sunrise_Sunset`, `incident_count`, `yearly_total_incidents`, `percent_of_total` |
| `yearly_top_states.csv` | `year`, `State`, `incident_count`, `rank` |



### Sample: Incidents by Year

| year | incident_count |
|------|----------------|
| 2023* | 246,633 |
| 2022 | 1,762,452 |
| 2021 | 1,563,753 |
| 2020 | 1,178,913 |
| 2019 | 954,303 |
| 2018 | 893,426 |
| 2017 | 718,093 |
| 2016 | 410,821 |

\* 2023 only has data through March.

<br>

## How to Run

1. Download `US_Accidents_March23.csv` from Kaggle.
2. In Databricks, upload it to the Unity Catalog Volume `dev.us_incidents_db.volume`, or change the paths in the notebook to where you put it.
3. Import `US_incidents_stats_cleaning.ipynb` into your Databricks workspace, attach it to a cluster and run all cells.
4. Find the results in `/Volumes/dev/us_incidents_db/volume/output/`.
