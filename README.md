# Retail Network Performance: demand forecasting, promotions and competition

**Store forecasting, promotions and competition** · Retail / Operations

[![ci](https://github.com/ayman-stat/retail-network/actions/workflows/ci.yml/badge.svg)](https://github.com/ayman-stat/retail-network/actions/workflows/ci.yml) · [Research notebooks](ds/README.md) · [Model card](ds/model_card.md) · [Architecture](docs/architecture.md) · [Case study](https://mohamedaymanstat.vercel.app/case-studies/retail-network-performance) · [Portfolio](https://mohamedaymanstat.vercel.app) · [CV](https://mohamedaymanstat.vercel.app/resume.pdf)

**Business question:** How much will each store sell over the next six weeks, and how are promotions and new competitors associated with sales?

| Dataset | Validation | Headline result |
| :--- | :--- | :--- |
| 1,115 stores, 1,017,209 store-days | Four rolling six-week backtests in 2015 | Forecast MAPE 7.7-8.2% vs 10.3-12.2% for a naive rule in every fold (7.9% vs 11.0% on the latest window) |

**Recommendation:** Keep the report's gradient-boosting model. A lightly tuned LightGBM challenger (12 Optuna trials) has slightly lower RMSPE pooled over the four folds (by 0.003) but is worse on the latest window, so the rule set before the comparison keeps the current model. Its P10-P90 intervals cover 75% of days, not the 80% target.

> **Evidence type: public data.** Rossmann Store Sales (Kaggle, 2015): 1,115 stores, Jan 2013 - Jul 2015. Promotion and competitor effects are observational estimates, not randomised ones. Nothing here is deployed.

[![Network overview — report preview](docs/img/01-network-overview.png)](docs/img/01-network-overview.png)

**Explore:** [Key findings](#key-findings) · [Research workflow](#research-workflow) · [Research evidence](#research-evidence) · [Dashboard gallery](#dashboard-gallery) · [Reproduce the report](#reproduce-the-report) · [Engineering checks](#engineering-checks)

## Decision context

Support staffing, promotion and network planning with store-level forecasts and effect estimates. Before operational use, the intervals need calibrating, holiday weeks need review, and the staffing value needs real labour data. The effect estimates rely on parallel trends and on promotion timing being unrelated to other demand shocks. See the [architecture guide](docs/architecture.md) and the [model card](ds/model_card.md).

## Key findings

- 2015 sales are up 3.3% like-for-like, driven by bigger baskets; like-for-like footfall is flat (-0.4%).
- Promotions are associated with 39% higher daily sales (weekday-matched): about half from more shoppers, half from bigger baskets. The loyalty promotion shows no lift.
- A nearby competitor opening is associated with 6-8% lower sales (event study, 131 openings: median −6.2%, mean −7.9%, 95% CI −9.8% to −6.0%); stores within 500 m lose about 16%.
- Footfall swings 30% across the week: staff to the peak, not the average.
- The forecast cuts error by 28% vs a naive baseline (an 8-week median by store, weekday and promotion): 7.9% vs 11.0% MAPE on the latest six weeks, and it beats the baseline in all four rolling folds.

## Semantic model and business intelligence

- Like-for-like sales and footfall in DAX (same stores, same months).
- Weekday-matched promotion uplift, decomposed into traffic and ticket.
- A slide-in filter panel per page (button + display-only bookmarks) with page-specific slicers, a Clear all button and a filter breadcrumb.

## Machine learning

- Forecast: gradient boosting on log sales with 27 features (calendar, promotions, holidays and distance to them, store encodings from the training window only).
- Backtest: trained to 18 Jun 2015, tested on 19 Jun - 31 Jul 2015 (a six-week holdout, as in the Kaggle competition); RMSPE 0.110 vs 0.148 for the baseline.
- Competition: difference-in-differences event study on 131 competitor openings.

## Research workflow

Three notebooks reproduce the report's forecast and effect numbers exactly, then test them harder ([ds/README](ds/README.md), [model card](ds/model_card.md)):

- [01 · EDA and time series](ds/notebooks/01_eda_time_series.ipynb): data audit, seasonality (weekday, payday, Christmas), STL and autocorrelation.
- [02 · Forecast model](ds/notebooks/02_forecast_model.ipynb): a four-fold rolling-origin backtest. The report's model beats every baseline in every fold (MAPE 7.7-8.2% vs 10.3-12.2% for the naive rule). A lightly tuned LightGBM challenger is not better on every fold, so the current model stays. Also covers error analysis, P10-P90 intervals, SHAP and staff-hours.
- [03 · Promotion and competitor effects](ds/notebooks/03_causal_effects.ipynb) (observational):
  - Promotions: +39% (95% CI +37% to +41%) with fixed effects and week-clustered errors.
  - Competitor openings: −7.9% (95% CI −9.8% to −6.0%) in an event study with flat pre-trends, placebo tests and a distance dose-response.

## Research evidence

| Rolling forecast evaluation | Competitor event study |
| :---: | :---: |
| [![Rolling forecast evaluation](ds/figures/02-backtest.png)](ds/figures/02-backtest.png) | [![Competitor event study](ds/figures/03-competitor-event-study.png)](ds/figures/03-competitor-event-study.png) |

## Dashboard gallery

| Page | Preview |
|---|---|
| 1. Network overview | <img src="docs/img/01-network-overview.png" width="420"> |
| 2. Store league table | <img src="docs/img/02-store-league-table.png" width="420"> |
| 3. Promotions | <img src="docs/img/03-promotions.png" width="420"> |
| 4. Competition | <img src="docs/img/04-competition.png" width="420"> |
| 5. Calendar & staffing | <img src="docs/img/05-calendar-staffing.png" width="420"> |
| 6. Sales forecast | <img src="docs/img/06-sales-forecast.png" width="420"> |
| 7. About & method | <img src="docs/img/07-about-method.png" width="420"> |
| Filter panel (open) | <img src="docs/img/08-filter-panel.png" width="420"> |

## Design

Every page states its finding as the title and names its source in the footer.

## Data

- [Rossmann Store Sales (Kaggle competition, 2015)](https://www.kaggle.com/competitions/rossmann-store-sales): 1,017,209 daily store records, Jan 2013 - Jul 2015; store-to-state map from entron/entity-embedding-rossmann. Licence: Kaggle competition rules.

The source licence does not allow redistribution, so `data/` is not committed and the MIT licence covers the code only. To rebuild the data, download the source files into `.raw/` as described at the top of `etl/build_data.py`, then run the ETL.

## Reproduce the report

1. Open `RetailNetwork.pbip` in Power BI Desktop (October 2026 or later; PBIR and DAX user-defined functions).
2. Build the data (step below). `DataSource` is set to `Local`; the committed `LocalDataFolder` is a placeholder, so set it to this repo's `data\` folder (or rebuild the model with `python build/model.py --local`), then refresh.
3. To rebuild everything from source:

```bash
pip install pandas numpy scikit-learn
python etl/build_data.py      # source data -> data/*.csv
python build/model.py         # writes the TMDL semantic model (placeholder data path; add --local for this machine's)
python build/report.py        # writes the PBIR report
```

The report and model are generated from code (`build/`, using a shared design toolkit), so every visual, measure and page is reviewable in a diff.

## Engineering checks

```bash
python -m pip install -r requirements-ci.txt
ruff check ds tests
pytest -q
```

These synthetic-data checks do not regenerate the datasets, execute all research notebooks, or validate the Power BI report in Desktop. For the full data-science workflow, follow [ds/README.md](ds/README.md).

## Limitations

- 180 stores have no data for Jul - Dec 2014 (a gap in the source); like-for-like compares only store-months present in both years.
- Competition data records only the nearest competitor.

## Related case studies

- [Olist Marketplace Performance](https://github.com/ayman-stat/olist-marketplace): E-commerce / marketplace
- [Retail Bank Campaign Strategy](https://github.com/ayman-stat/bank-campaign-strategy): Banking / direct marketing
- [CVM Command Centre: retention, churn and offer experiments](https://github.com/ayman-stat/cvm-experiments): CVM / retention / experimentation
- [Card Portfolio & Risk](https://github.com/ayman-stat/card-portfolio-risk): Payments / cards / credit risk
- [Telecom Churn & Subscriber Value](https://github.com/ayman-stat/telecom-churn-value): Telecom / CVM

---
## Work with me

Mohamed Ayman, Senior Data Scientist: customer analytics, experimentation and applied statistics. Open to senior roles (remote, or relocating to KSA, UAE or Qatar), part-time contracts and scoped projects.

[Hire me](https://mohamedaymanstat.vercel.app/hire) · [Consulting services](https://mohamedaymanstat.vercel.app/services) · [Case study](https://mohamedaymanstat.vercel.app/case-studies/retail-network-performance) · [Portfolio](https://mohamedaymanstat.vercel.app) · [CV (PDF)](https://mohamedaymanstat.vercel.app/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mohamed-ghareb/) · [GitHub](https://github.com/ayman-stat)
