# NYC Taxi dbt Project

[![dbt build & publish](https://github.com/SayedHP/nyc-taxi-dbt/actions/workflows/dbt_build.yml/badge.svg)](https://github.com/SayedHP/nyc-taxi-dbt/actions/workflows/dbt_build.yml)
[![dbt Docs](https://img.shields.io/badge/docs-live-ff7a1a)](https://sayedhp.github.io/nyc-taxi-dbt/)
[![DuckDB](https://img.shields.io/badge/engine-DuckDB-FFF000?logo=duckdb&logoColor=black)](https://duckdb.org/)
[![dbt](https://img.shields.io/badge/transform-dbt-FF694B?logo=dbt&logoColor=white)](https://www.getdbt.com/)

An end-to-end **dbt + DuckDB** analytics pipeline analyzing **2025 NYC TLC Green Taxi** trip records, developed in [Rosetta DBT Studio](https://rosettadb.io/download-dbtstudio.html).  
Every push to `main` (and a scheduled weekly run) automatically builds and tests the warehouse in GitHub Actions, publishes `prod.duckdb` as a GitHub Release asset, and deploys interactive documentation to GitHub Pages.

---

## Project Overview

| Component | Description | Location |
|---|---|---|
| **Pipeline** | `raw.green_trips` → `trips` (view) → 3 analytical mart tables | `models/` |
| **Seed Data** | NYC TLC taxi zone lookup reference table | `seeds/taxi_zone_lookup.csv` |
| **Data Quality** | `unique`, `not_null`, and `accepted_values` tests | `models/schema.yml`, `seeds/seeds.yml` |
| **Documentation** | Auto-generated dbt docs & interactive lineage graph | [Live Docs Site](https://sayedhp.github.io/nyc-taxi-dbt/) |
| **CI/CD** | Automated `dbt build`, release publishing & Pages deploy | `.github/workflows/dbt_build.yml` |
| **Environments** | Local `dev` in Rosetta Studio; `prod` in GitHub Actions CI | `profiles.yml`, `ci/profiles.yml` |
| **Warehouse** | Published `prod.duckdb` release artifact | [Warehouse Release](https://github.com/SayedHP/nyc-taxi-dbt/releases/tag/warehouse) |
| **Ingestion** | Script to fetch 12 monthly 2025 Parquet files into DuckDB | `scripts/download_data.py` |

---

## Data Models

* **`raw.green_trips`** *(Source)* — Consolidated 2025 NYC TLC Green Taxi trip records loaded from monthly Parquet files.
* **`taxi_zone_lookup`** *(Seed)* — Mapping of `LocationID` to NYC boroughs and zones.
* **`trips`** *(View)* — Cleaned and standardized trip-level view with normalized timestamps, durations, and fare fields.
* **`trips_per_month`** *(Table)* — Monthly trip counts and average fares broken down by pickup borough.
* **`top_pickup_zones`** *(Table)* — Highest-volume pickup zones ranked by trip volume and revenue metrics.
* **`monthly_summary`** *(Table)* — Executive monthly rollup of total trips, distance, and fare totals.

---

## Query the Published Warehouse

You can query the production DuckDB warehouse directly over HTTPS without downloading the repository—using the DuckDB CLI or Python.

### Using DuckDB SQL
```sql
install httpfs; load httpfs;
attach '[https://github.com/SayedHP/nyc-taxi-dbt/releases/download/warehouse/prod.duckdb](https://github.com/SayedHP/nyc-taxi-dbt/releases/download/warehouse/prod.duckdb)' as taxi (read_only);
select * from taxi.main.top_pickup_zones;
```

### Using Rosetta Studio's Python Environment (Windows PowerShell)
```powershell
& "$env:APPDATA\rosetta-dbt-studio\venv\Scripts\python.exe" -c "import duckdb; con = duckdb.connect(); con.execute('''install httpfs; load httpfs; attach '[https://github.com/SayedHP/nyc-taxi-dbt/releases/download/warehouse/prod.duckdb](https://github.com/SayedHP/nyc-taxi-dbt/releases/download/warehouse/prod.duckdb)' as taxi (read_only);'''); con.sql('select * from taxi.main.top_pickup_zones').show()"
```

The published `prod.duckdb` file contains `raw.green_trips`, the `taxi_zone_lookup` seed, the `trips` view, and all three mart tables under `main`.

---

## Run It Locally

### Option 1: Rosetta DBT Studio
1. Clone this repository:
   ```bash
   git clone [https://github.com/SayedHP/nyc-taxi-dbt.git](https://github.com/SayedHP/nyc-taxi-dbt.git)
   ```
2. Open the project folder in [Rosetta DBT Studio](https://rosettadb.io/download-dbtstudio.html).
3. Run `scripts/download_data.py` (if `nyc_taxi_dev.duckdb` is not already populated), then click **Build** to materialize and test all models against the `dev` target.
4. To serve local dbt docs from Rosetta's integrated PowerShell terminal and view them at `http://localhost:8080`:
   ```powershell
   & "$env:APPDATA\rosetta-dbt-studio\venv\Scripts\dbt.exe" docs generate --target dev
   & "$env:APPDATA\rosetta-dbt-studio\venv\Scripts\dbt.exe" docs serve --target dev --no-browser --port 8080
   ```

### Option 2: Command Line (Reproducing CI)

**macOS / Linux (bash):**
```bash
pip install -r requirements.txt
export DUCKDB_PATH=data/prod.duckdb
python scripts/download_data.py
dbt build --profiles-dir ci
```

**Windows (PowerShell):**
```powershell
pip install -r requirements.txt
$env:DUCKDB_PATH = "data/prod.duckdb"
python scripts/download_data.py
dbt build --profiles-dir ci
```

---

## Data Source

* **NYC Taxi & Limousine Commission (TLC) Trip Record Data:** [nyc.gov/site/tlc/about/tlc-trip-record-data.page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)