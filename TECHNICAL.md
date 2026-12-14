# Technical Reference | California Robotaxi Scorecard

[Project overview](README.md) · [Dashboard showcase](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/) · [dbt documentation](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

## 1. How it fits together

Public autonomous-vehicle records go in; validated analytical tables and a Power BI report come out. Everything runs locally.

```mermaid
flowchart LR
    A[Public source files] --> B[Python: extract and parse]
    B --> C[DuckDB: raw landing]
    C --> D[dbt: models and tests]
    D --> E[Model CSVs]
    E --> F[Power BI]
    G[DMV permit reference] --> F
```

| **362** | **~8 GB** | **20** | **9** |
| :---: | :---: | :---: | :---: |
| CPUC source files | Raw data | dbt models | Fact tables |

Python handles extraction and parsing, DuckDB stores the data, dbt transforms and tests it, and Power BI reports on it.

## 2. Data model

10 staging models and 10 mart models: nine fact tables (service, trip outcomes, incidents, census tracts, service area, pilot metrics, federal crash reports, human-driver benchmark, rider-only miles) and one county dimension. DMV permit data is loaded straight into Power BI.

[![dbt lineage](docs/dbt_lineage.png)](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

Design choices worth knowing:

- **Text first.** Raw files land in DuckDB as text with standard column names, then dbt casts them. A renamed column or changed number format cannot silently drop rows.
- **Schema drift is expected.** The 362 files change layout between quarters (one "CSV" is really an Excel workbook), so extraction detects the real file type and records every file in a manifest for lineage.
- **Count flags, not rows.** Collisions come from Y/N flags, not from the number of incident rows.
- **Missing is not zero.** A quarter with no incident file stays in the data with a blank rate.

## 3. Data quality

| Total tests | Passed | Warnings | Failed |
| :---: | :---: | :---: | :---: |
| **33** | **30** | **3** | **0** |

- The three warnings document known source gaps: collision counts that differ between two CPUC sources, one quarter without incident coverage, and unfulfilled trips with no stated reason.
- Every fact table has a grain test (no duplicate keys). Totals reconcile between trip-level and month-level files.
- 12 saved DAX regression checks cover the safety measures when coverage is missing or mixed (`powerbi/scorecard.SemanticModel/DAXQueries/`).
- Results: [`data/model/test_results.csv`](data/model/test_results.csv). Passing tests do not guarantee error-free source data.

## 4. From Python SQL to dbt

The first version built the tables with Python-run SQL and a hand-written test file. It worked but had no lineage view, no model documentation and no standard way to test. I moved the transformations to dbt Core with DuckDB and kept the original for comparison.

- **How it was verified:** `pipeline/parity_check.py` compares every dbt table with its original Python-built twin in both directions (`EXCEPT`). All nine fact tables matched with zero rows on either side. The CSVs hold the same rows; only the order differs (deterministic `ORDER BY ALL`).
- **Test counts:** the original SQL tests reported 43 checks because some were counted per quarter or table. The dbt count (33) is not a like-for-like comparison.
- **Lessons:** keep empty-coverage quarters visible, land raw values as text before casting, and prove a refactor is equivalent rather than relying on passing tests alone.
- **Legacy scripts:** `step03_build_model_tables.py` and `step04_tests.sql` are the original implementation, kept for the parity check. `test_results.csv` now comes from the dbt run.

## 5. Run it

You only need this to rebuild from scratch. The published PBIX and the committed CSVs work without it.

```bash
# DuckDB command-line tool (macOS shown; any install works)
brew install duckdb

# Extraction environment
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Separate dbt environment (Python 3.12)
python3.12 -m venv .venv-dbt
.venv-dbt/bin/pip install -r requirements-dbt.txt
```

Place the original source archives (not included in this repository) under `data/raw/Datasets/` in three folders: `CPUC Deployment Data/`, `CPUC Pilot Data/` and `Waymo Safety Data/`. Then, from the repository root:

```bash
export DBT_PROFILES_DIR="$PWD/dbt"
export DBT="$PWD/.venv-dbt/bin/dbt"

python pipeline/run_all.py                     # default: dbt engine
python pipeline/run_all.py --engine python     # original Python SQL version
python pipeline/run_all.py --engine both       # both versions plus parity check
python pipeline/run_all.py --from-landing      # skip extraction (needs existing staging data)
```

Final tables are written to `data/model/`. Set `DUCKDB` if the DuckDB executable is not on your PATH.

## 6. Power BI

- **Just look:** download the [PBIX](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/download/v1.0.0/California_Robotaxi_Scorecard.pbix) (data included, opens offline in Power BI Desktop on Windows) or view the [PDF report](docs/reports/California_Robotaxi_Scorecard.pdf).
- **Refresh the editable project:** open `powerbi/scorecard.pbip`, go to **Transform data → Manage Parameters**, set `DataFolder` to your local `data/model/` folder (with the trailing separator), then apply and refresh.

## 7. Repository map

```text
README.md            business findings
TECHNICAL.md         this file
data/model/          analytical CSVs (committed so Power BI can refresh without the 8 GB raw data)
data/reference/      county and DMV permit reference data
pipeline/            step01 extract, step02 parse pilot workbooks, step03a land raw data,
                     export_marts, parity_check, run_all (step03 + step04 = original Python SQL build and tests)
dbt/                 staging and mart models, tests, macros, exposure
powerbi/             PBIP source project and saved DAX queries
docs/                PDF report, dashboard images, showcase site, dbt docs, lineage image
```

Analytical limitations (December 2024 coverage, the June 2025 federal reporting change, benchmark comparability) are listed in the [README](README.md#a-few-things-worth-knowing).

---

Independent portfolio analysis by **Hrishad Amre**.
