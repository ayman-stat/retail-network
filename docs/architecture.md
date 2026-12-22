# Architecture

How the ETL, the research notebooks and the code-generated Power BI project fit together. Nothing here is a deployed service.

## Components

```mermaid
flowchart TD
    A[Public source datasets] --> B[ETL: etl/build_data.py]
    B --> C[Derived data and report metrics]
    A --> D[Feature engineering: ds/features.py]
    D --> E[Research notebooks: ds/notebooks]
    E --> F[Evaluation artifacts and model card]
    C --> G[TMDL generator: build/model.py]
    G --> H[Power BI semantic model]
    C --> I[PBIR generator: build/report.py]
    I --> J[Power BI report]
    H --> J
    K[Tests and CI] -.-> D
    K -.-> E
```

The notebooks reproduce the ETL's published numbers, then test them with a rolling backtest and a challenger model. A notebook result does not change the report until the ETL is updated.

| Layer | Location | Responsibility |
|---|---|---|
| Ingestion and transformation | `etl/build_data.py` | Source-specific preparation and derived tables |
| Modelling | `ds/features.py`, `ds/notebooks/` | Features, validation, comparison and decision analysis |
| Evaluation | `ds/dskit/`, `ds/reports/metrics.json` | Reusable metrics and published research artifacts |
| Presentation | `build/`, PBIP/PBIR/TMDL | Generated report and semantic model |
| Assurance | `tests/`, `.github/workflows/ci.yml` | Synthetic-data regression checks |

## Reproduction and review

1. Review data sources, licence and prerequisites in [README](../README.md).
2. Install the CI environment with `python -m pip install -r requirements-ci.txt`; run `ruff check ds tests` and `pytest -q`.
3. Follow the data-science [reproduction instructions](../ds/README.md) with the permitted raw inputs. Record Python and dependency versions, source dataset version and checksums for any externally obtained files.
4. Rebuild the semantic model and report using the commands in the root README. The committed `LocalDataFolder` is a placeholder; point it at your own `data\` folder (or build with `python build/model.py --local`) before refreshing in Power BI Desktop.
5. Review changes to figures and metrics with the [model card](../ds/model_card.md). Do not silently replace published benchmark results.

## Design choice: research and report kept separate

The report keeps the ETL's benchmark numbers; the notebooks compare challengers against them. A new experiment therefore does not silently change the dashboard, but report and notebook metrics have to be labelled and reviewed together before the report model is replaced.
