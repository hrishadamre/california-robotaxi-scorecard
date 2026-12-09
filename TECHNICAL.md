# Technical reference — California Robotaxi Scorecard

[Business case study](README.md) · [Dashboard showcase](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/) · [dbt documentation](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

## Architecture

Python extracts and parses public files, lands raw tables in DuckDB, and exports dbt marts as CSVs for Power BI. The dbt layer contains 10 staging models and 10 mart models (nine fact tables and a county dimension). DMV permit data is also read directly from the reference CSV by Power BI.

```mermaid
flowchart LR
    A[Public source files] --> B[Python extraction and parsing]
    B --> C[DuckDB raw tables]
    C --> D[dbt staging and marts]
    D --> E[Model CSVs]
    E --> F[Power BI report]
    G[DMV permit reference CSV] --> F
```

![dbt transformation lineage](docs/dbt_lineage.png)

The lineage screenshot represents the dbt transformation graph, not every external input to Power BI.

## Repository guide

| Path | Purpose |
|---|---|
| `pipeline/` | Extraction, parsing, landing, export, orchestration and original Python SQL implementation |
| `dbt/` | Transformation models, macros, tests and report exposure |
| `data/model/` | Exported analytical CSVs and dbt test results |
| `data/reference/` | County and DMV permit reference files |
| `powerbi/` | Version-controlled PBIP, report and semantic model definitions |
| `docs/reports/` | Six-page PDF report |
| `docs/dashboard/` | Dashboard preview images |
| `docs/showcase/` | Public presentation website |
| `docs/dbt/` | Published dbt documentation |
| `docs/MIGRATION.md` | Migration and parity verification notes |

The standalone PBIX is distributed via [GitHub Releases](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/latest). Raw source archives, intermediate data, local environments and Power BI caches are not intended for version control.

## Open the Power BI report

For viewing, download the PBIX from Releases and open it in Power BI Desktop on Windows. Imported data is included. To refresh or develop the PBIP project, clone the repository, open `powerbi/scorecard.pbip`, and use **Home → Transform data → Manage Parameters** to set `DataFolder` to the absolute path of the local `data/model/` directory, including its trailing directory separator. Keep `data/reference/` as a sibling of `data/model/`; the permit query uses the relative path `..\reference\dmv_permits.csv`. Apply changes and refresh. No pipeline rebuild is necessary to use the committed CSVs.

## Rebuild the analytical data (optional)

This requires the original public datasets, not just the committed model CSVs. Python 3.10+ is used for extraction; the documented dbt environment uses Python 3.12. Install the DuckDB CLI separately (on macOS, `brew install duckdb`).

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python3.12 -m venv .venv-dbt
.venv-dbt/bin/pip install -r requirements-dbt.txt
```

Place the original quarterly ZIP files and Waymo CSVs in the layout expected by `pipeline/common.py`, `step01_extract_and_manifest.py` and `step03a_land_raw.py`:

```text
data/raw/Datasets/
  CPUC Deployment Data/   # quarterly ZIPs
  CPUC Pilot Data/        # quarterly ZIPs
  Waymo Safety Data/      # CSV1*.csv, CSV2*.csv, CSV3*.csv
```

The committed reference files remain under `data/reference/`. Source entry points are listed in the main README. The raw archive is not included; equivalent newer downloads are not guaranteed to reproduce this historical snapshot exactly.

Check that `dbt/profiles.yml` exists. If absent, create it with the local, credential-free configuration used by the archived project:

```yaml
robotaxi:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: ../data/staging/av.duckdb
      threads: 1
```

If dbt does not discover that profile, set `DBT_PROFILES_DIR` to the absolute `dbt/` directory before running the pipeline. The orchestrator executes dbt from that directory. Set `DUCKDB` to the executable path if the DuckDB CLI is not on PATH; set `DBT` to override the dbt executable if needed.

```bash
export DBT_PROFILES_DIR="$PWD/dbt"
python pipeline/run_all.py                # default dbt engine
# Optional alternatives:
# python pipeline/run_all.py --engine python
# python pipeline/run_all.py --engine both
# python pipeline/run_all.py --from-landing
```

`--engine both` runs the original Python implementation, dbt and the parity check. `--from-landing` skips extraction and pilot parsing; existing staging inputs are required. See [pipeline documentation](pipeline/README.md) and [migration notes](docs/MIGRATION.md).

## Data quality and methodological choices

- Schema drift is handled through column resolution and legacy pilot-workbook parsing. File signatures are used to identify a mislabeled Excel workbook.
- Collisions are counted from reported flags rather than raw event-row counts. Fact-table grain checks guard against duplicate analytical keys.
- dbt validation: 33 tests, 30 passes, 3 warnings, 0 failures. Results are exported to `data/model/test_results.csv`.
- The three warning tests concern collision-source disagreements, missing incident coverage for a deployment quarter, and missing reasons for some unfulfilled requests. See the CSV for the affected-row counts.
- Migration parity checks matched all nine fact tables against the original Python implementation. The original 43-check suite is distinct from the 33-test dbt suite.
- Twelve Power BI safety regression checks passed in the documented execution. This does not establish correctness for every possible filter state.
- December 2024 is a partial quarter with missing CPUC incident coverage. Its trips are excluded from the safety-rate denominator. Missing coverage is not a zero-collision observation.
- CPUC collision rates use exact 95% Poisson confidence intervals. Overlapping intervals do not establish equivalent risk. Federal reporting changed June 16, 2025, limiting comparisons across the change.
- Waymo's published mileage-based human benchmarks are not directly comparable with CPUC trip-based rates. DMV permit categories overlap and source lists have different update dates.
- Redacted information is not inferred. Assault/harassment complaint fields and street addresses and ZIP codes from federal crash records are deliberately excluded from the analytical outputs.

Validation supports internal consistency, not independent certification of source filings. The public website is a static report gallery; interactive filters are available in the downloadable Power BI file.
