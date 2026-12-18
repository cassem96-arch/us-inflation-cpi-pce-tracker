# RESULTS: U.S. Inflation (CPI, Core CPI, PCE & Shelter) Tracker

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-10-01** (34 months).

## Data cleaning log

- Frequency: **monthly** (warm-up from `2023-01-01`)
- Rows loaded (incl. warm-up): **47**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **1**
- Single-series gap values forward-filled: **4**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **34**

## Period summary (2024-01-01 to 2026-10-01)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Headline CPI (All Items) (`CPIAUCSL`) | 308.74 | 337.48 | +9.31% | 309.70 (2024-01-01) | 337.48 (2026-10-01) | 14 | Uptrend |
| Core CPI (Ex Food & Energy) (`CPILFESL`) | 313.19 | 339.90 | +8.53% | 314.32 (2024-01-01) | 339.90 (2026-10-01) | 21 | Uptrend |
| Headline PCE Price Index (`PCEPI`) | 121.76 | 132.70 | +8.99% | 122.21 (2024-01-01) | 132.70 (2026-10-01) | 21 | Uptrend |
| Core PCE Price Index (`PCEPILFE`) | 120.69 | 131.31 | +8.80% | 121.20 (2024-01-01) | 131.31 (2026-10-01) | 28 | Uptrend |
| CPI Shelter (`CUSR0000SAH1`) | 390.14 | 433.22 | +11.04% | 392.32 (2024-01-01) | 433.22 (2026-10-01) | 26 | Uptrend |
| CPI Energy (`CPIENGSL`) | 280.76 | 340.20 | +21.17% | 272.68 (2024-09-01) | 340.20 (2026-10-01) | 3 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Headline CPI (All Items) | 2024 | 12 | 308.74 | 317.60 | +2.87% | 6 | 6 | 0 |
| Headline CPI (All Items) | 2025 | 12 | 317.60 | 326.03 | +2.65% | 5 | 5 | 0 |
| Headline CPI (All Items) | 2026 | 10 | 326.03 | 337.48 | +3.51% | 3 | 3 | 0 |
| Core CPI (Ex Food & Energy) | 2024 | 12 | 313.19 | 323.26 | +3.21% | 9 | 9 | 0 |
| Core CPI (Ex Food & Energy) | 2025 | 12 | 323.26 | 331.81 | +2.65% | 6 | 6 | 0 |
| Core CPI (Ex Food & Energy) | 2026 | 10 | 331.81 | 339.90 | +2.44% | 6 | 6 | 0 |
| Headline PCE Price Index | 2024 | 12 | 121.76 | 124.98 | +2.65% | 6 | 6 | 0 |
| Headline PCE Price Index | 2025 | 12 | 124.98 | 128.46 | +2.78% | 10 | 10 | 0 |
| Headline PCE Price Index | 2026 | 10 | 128.46 | 132.70 | +3.31% | 5 | 5 | 0 |
| Core PCE Price Index | 2024 | 12 | 120.69 | 124.20 | +2.90% | 8 | 8 | 0 |
| Core PCE Price Index | 2025 | 12 | 124.20 | 127.77 | +2.87% | 11 | 11 | 0 |
| Core PCE Price Index | 2026 | 10 | 127.77 | 131.31 | +2.78% | 9 | 9 | 0 |
| CPI Shelter | 2024 | 12 | 390.14 | 408.17 | +4.62% | 12 | 12 | 0 |
| CPI Shelter | 2025 | 12 | 408.17 | 421.04 | +3.15% | 10 | 10 | 0 |
| CPI Shelter | 2026 | 10 | 421.04 | 433.22 | +2.89% | 4 | 4 | 0 |
| CPI Energy | 2024 | 12 | 280.76 | 279.83 | -0.33% | 1 | 1 | 0 |
| CPI Energy | 2025 | 12 | 279.83 | 285.62 | +2.07% | 1 | 1 | 0 |
| CPI Energy | 2026 | 10 | 285.62 | 340.20 | +19.11% | 1 | 1 | 0 |

## Regime analysis (CPI Energy Index terciles)

Tercile cut points computed from `CPIENGSL` over the analysis window: Low <= **278.906**, Medium, High > **284.648**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Headline CPI (All Items) | Low | 12 | 317.93 | +0.18% | +0.19% | 3 | 25.0% |
| Headline CPI (All Items) | Medium | 11 | 319.79 | +0.25% | +0.25% | 7 | 63.6% |
| Headline CPI (All Items) | High | 11 | 329.21 | +0.36% | +0.44% | 4 | 36.4% |
| Core CPI (Ex Food & Energy) | Low | 12 | 323.94 | +0.23% | +0.23% | 5 | 41.7% |
| Core CPI (Ex Food & Energy) | Medium | 11 | 325.41 | +0.24% | +0.24% | 8 | 72.7% |
| Core CPI (Ex Food & Energy) | High | 11 | 332.85 | +0.25% | +0.26% | 8 | 72.7% |
| Headline PCE Price Index | Low | 12 | 125.31 | +0.18% | +0.18% | 6 | 50.0% |
| Headline PCE Price Index | Medium | 11 | 125.99 | +0.27% | +0.27% | 10 | 90.9% |
| Headline PCE Price Index | High | 11 | 129.61 | +0.32% | +0.34% | 5 | 45.5% |
| Core PCE Price Index | Low | 12 | 124.63 | +0.22% | +0.22% | 9 | 75.0% |
| Core PCE Price Index | Medium | 11 | 125.22 | +0.27% | +0.27% | 10 | 90.9% |
| Core PCE Price Index | High | 11 | 128.47 | +0.26% | +0.26% | 9 | 81.8% |
| CPI Shelter | Low | 12 | 408.98 | +0.31% | +0.31% | 12 | 100.0% |
| CPI Shelter | Medium | 11 | 410.44 | +0.29% | +0.29% | 7 | 63.6% |
| CPI Shelter | High | 11 | 422.34 | +0.33% | +0.33% | 7 | 63.6% |
| CPI Energy | Low | 12 | 275.92 | -0.48% | +0.70% | 0 | 0.0% |
| CPI Energy | Medium | 11 | 282.03 | +0.45% | +1.00% | 2 | 18.2% |
| CPI Energy | High | 11 | 315.78 | +1.93% | +3.31% | 1 | 9.1% |
