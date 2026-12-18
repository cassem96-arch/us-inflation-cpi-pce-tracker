# U.S. Inflation (CPI, Core CPI, PCE & Shelter) Tracker

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Compares headline and core inflation gauges (CPI and the Federal Reserve's preferred PCE price index) alongside shelter and energy components to separate sticky services inflation from volatile energy swings.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `monthly` calendar, truncates to the common end date (`2026-10-01`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `3`- and `6`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-01 to 2026-10-01)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **34 months** analyzed (`2024-01-01` to `2026-10-01`), with **0** missing values remaining after cleaning.
- **Headline CPI (All Items) (`CPIAUCSL`)**: latest **337.48** (+9.31% vs end-2023), currently in **Uptrend**.
- **Period range for Headline CPI (All Items)**: low of **309.70** (2024-01-01) to high of **337.48** (2026-10-01).
- **Unusual-move alerts**: **14** flagged for `CPIAUCSL` (|change| > 2x prior 6-period std dev).
- **Core CPI (Ex Food & Energy) (`CPILFESL`)**: latest **339.90** (+8.53% since end-2023).
- **Headline PCE Price Index (`PCEPI`)**: latest **132.70** (+8.99% since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `CPIAUCSL` | Headline CPI (All Items) | Monthly, index 1982-84=100 | [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL) | 2026-12-18 04:45 CT | 1947-01-01 to 2026-11-01 |
| `CPILFESL` | Core CPI (Ex Food & Energy) | Monthly, index 1982-84=100 | [CPILFESL](https://fred.stlouisfed.org/series/CPILFESL) | 2026-12-18 04:45 CT | 1957-01-01 to 2026-11-01 |
| `PCEPI` | Headline PCE Price Index | Monthly, index 2017=100 | [PCEPI](https://fred.stlouisfed.org/series/PCEPI) | 2026-12-18 04:45 CT | 1959-01-01 to 2026-10-01 |
| `PCEPILFE` | Core PCE Price Index | Monthly, index 2017=100 | [PCEPILFE](https://fred.stlouisfed.org/series/PCEPILFE) | 2026-12-18 04:45 CT | 1959-01-01 to 2026-10-01 |
| `CUSR0000SAH1` | CPI Shelter | Monthly, index 1982-84=100 | [CUSR0000SAH1](https://fred.stlouisfed.org/series/CUSR0000SAH1) | 2026-12-18 04:45 CT | 1953-01-01 to 2026-11-01 |
| `CPIENGSL` | CPI Energy | Monthly, index 1982-84=100 | [CPIENGSL](https://fred.stlouisfed.org/series/CPIENGSL) | 2026-12-18 04:45 CT | 1957-01-01 to 2026-11-01 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `CPI Energy Index` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
