
# Technical Reference | California Robotaxi Scorecard

[Project overview](README.md) · [Dashboard showcase](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/) · [dbt documentation](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

## 1. Architecture

A reproducible data pipeline that transforms public autonomous vehicle records into validated analytical datasets for Power BI.

```mermaid
flowchart LR
    A[Public source files] --> B[Python]
    B --> C[DuckDB]
    C --> D[dbt]
    D --> E[Model CSVs]
    E --> F[Power BI]
    G[DMV reference data] --> F

    style A fill:#E2E8F0,color:#1E293B
    style B fill:#3776AB,color:#FFFFFF
    style C fill:#FFF000,color:#222222
    style D fill:#FF694B,color:#FFFFFF
    style E fill:#D1FAE5,color:#065F46
    style F fill:#F2C811,color:#222222
    style G fill:#E2E8F0,color:#1E293B
```

| **362** | **~8 GB** | **20** | **9** |
| :---: | :---: | :---: | :---: |
| CPUC source files | Raw data | dbt models | Fact tables |

### Technology stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

Python handles extraction and parsing, DuckDB provides analytical storage, dbt manages transformations and testing, and Power BI delivers the reporting layer.

---

## 2. Data modeling

The transformation layer consists of **10 staging models and 10 mart models**, including nine fact tables and a county dimension.

[![dbt transformation lineage](docs/dbt_lineage.png)](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

[Explore interactive dbt lineage and model documentation →](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

| Analytical area | Fact table |
| :--- | :--- |
| Service performance | `fact_service_month` |
| Trip outcomes | `fact_trip_outcome_q` |
| Reported incidents | `fact_incident_q` |
| Census-tract reporting | `fact_tract_q` |
| Service-area coverage | `fact_service_area_m` |
| Pilot operations | `fact_pilot_metrics_q` |
| Federal crash reports | `fact_federal_crash_m` |
| Human-driver benchmarks | `fact_benchmark` |
| Rider-only mileage | `fact_rider_only_miles` |

DMV permit reference data is imported separately into Power BI.

---

## 3. Data quality

| Total tests | Passed | Warnings | Failed |
| :---: | :---: | :---: | :---: |
| **33** | **30** | **3** | **0** |

[![Data validation and methodology](docs/dashboard/methods.png)](docs/dashboard/methods.png)

Additional validation:

- **12/12** Power BI safety regression checks passed.
- Migration parity checks matched all nine analytical fact tables.
- Three warning tests document collision-source discrepancies, missing incident coverage and missing unfulfilled-trip reasons.

[View test results](data/model/test_results.csv) · [Migration and parity checks](docs/MIGRATION.md)

Passing validation does not guarantee error-free source data.

---

## 4. Reproduce the project

### Environment setup

Install Python, Python 3.12 for the dbt environment, and the DuckDB command-line tool.

```bash
# macOS: install DuckDB CLI
brew install duckdb

# Python extraction environment
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Separate dbt environment
python3.12 -m venv .venv-dbt
.venv-dbt/bin/pip install -r requirements-dbt.txt
```

### Source data

Place the original source archives under:

```text
data/raw/Datasets/
├── CPUC Deployment Data/
├── CPUC Pilot Data/
└── Waymo Safety Data/
```

The original raw datasets are not included in this repository.

### dbt configuration

If a local `dbt/profiles.yml` is not available, create one:

```yaml
robotaxi:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: ../data/staging/av.duckdb
      threads: 1
```

### Run the pipeline

From the repository root:

```bash
export DBT_PROFILES_DIR="$PWD/dbt"
export DBT="$PWD/.venv-dbt/bin/dbt"

python pipeline/run_all.py
```

The default engine uses dbt. Final analytical datasets are exported to `data/model/`.

[Pipeline scripts and execution options →](pipeline/README.md)

---

## 5. Power BI

| Resource | Access |
| :--- | :--- |
| Public dashboard gallery | [Explore dashboards](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/) |
| Complete report | [View PDF](docs/reports/California_Robotaxi_Scorecard.pdf) |
| Standalone interactive report | [Download PBIX](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/download/v1.0.0/California_Robotaxi_Scorecard.pbix) |
| Editable Power BI project | [Browse PBIP files](powerbi/) |

The PBIX includes imported analytical data and can be opened directly in Power BI Desktop on Windows.

**To refresh the source project:**

1. Open `powerbi/scorecard.pbip`.
2. Navigate to **Transform data → Manage Parameters**.
3. Set `DataFolder` to your local `data/model/` directory, including the trailing separator.
4. Apply changes and refresh.

A full pipeline rebuild is not required to explore the existing report.

---

## 6. Repository structure

```text
california-robotaxi-scorecard/
├── README.md                  # Business findings
├── TECHNICAL.md               # Technical reference
├── requirements.txt           # Python dependencies
├── requirements-dbt.txt       # dbt dependencies
│
├── data/
│   ├── model/                 # Analytical CSVs
│   └── reference/             # Supporting datasets
│
├── pipeline/                  # Extraction and orchestration
├── dbt/                       # SQL models and tests
├── powerbi/                   # PBIP source project
│
└── docs/
    ├── reports/               # PDF report
    ├── dashboard/             # Dashboard images
    ├── showcase/              # Public showcase website
    ├── dbt/                   # Published dbt documentation
    ├── dbt_lineage.png
    └── MIGRATION.md
```

### Analytical limitations

- December 2024 lacks CPUC incident coverage and is excluded from collision-rate calculations.
- CPUC safety rates use exact 95% Poisson confidence intervals.
- Federal reporting changes limit comparisons across June 16, 2025.
- Mileage-based human benchmarks and trip-based collision rates are not directly comparable.
- Redacted information is not inferred; undefined estimates remain blank.

---

Independent portfolio analysis by **Hrishad Amre**.
