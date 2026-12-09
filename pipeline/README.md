
# Data Pipeline

This directory contains the extraction, parsing, transformation orchestration and export scripts behind the California Robotaxi Scorecard.

The pipeline converts public autonomous vehicle source files into analytical datasets for Power BI.

For environment setup, dependencies, source data layout and dbt configuration, see the [Technical Reference](../TECHNICAL.md).

## Pipeline overview

```mermaid
flowchart LR
    A[Raw source files] --> B[Extract and manifest]
    B --> C[Parse pilot workbooks]
    C --> D[Land raw data in DuckDB]
    D --> E[dbt transformations]
    E --> F[Data quality tests]
    F --> G[Export analytical CSVs]
    G --> H[Power BI]
```

## Run the pipeline

Execute these commands from the repository root after completing the environment setup.

```bash
# Default dbt engine
python pipeline/run_all.py

# Original Python SQL implementation
python pipeline/run_all.py --engine python

# Both implementations and parity checks
python pipeline/run_all.py --engine both

# Skip extraction and pilot workbook parsing
python pipeline/run_all.py --from-landing
```

The `--from-landing` option requires existing staging inputs.

## Script reference

| Script | Engine | Purpose |
|---|---|---|
| `step01_extract_and_manifest.py` | Shared | Extracts quarterly archives and generates a file manifest |
| `step02_parse_pilot_workbooks.py` | Shared | Parses pilot-era Excel workbooks |
| `step03a_land_raw.py` | dbt | Loads raw source records into DuckDB tables |
| `../dbt/` | dbt | Cleans, transforms and validates analytical tables |
| `export_marts.py` | dbt | Exports analytical tables to `data/model/` |
| `step03_build_model_tables.py` | Python | Original SQL aggregation implementation |
| `step04_tests.sql` | Python | Original SQL validation checks |
| `parity_check.py` | Both | Compares analytical outputs between implementations |
| `run_all.py` | Both | Coordinates pipeline execution |

## Outputs

The analytical CSVs and exported validation results are stored in:

    data/model/

Supporting county and DMV reference datasets are stored in:

    data/reference/

These datasets support the Power BI report without requiring the original source archives for local viewing.

## Why retain both engines?

The dbt engine is the default transformation implementation.

The original Python SQL implementation is retained to support migration verification and reproducibility. Parity checks matched all nine analytical fact tables in the documented migration.

See [Migration and parity verification](../docs/MIGRATION.md).

## Related documentation

- [Technical reference](../TECHNICAL.md)
- [Business findings](../README.md)
- [dbt documentation](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)
- [Dashboard showcase](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/)
