# Market Briefing Memo: U.S. Inflation (CPI, Core CPI, PCE & Shelter) Tracker

**As of 2026-10-01**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-10-01**, **Headline CPI (All Items) (`CPIAUCSL`)** stood at **337.48**, a move of **+9.31%** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **14** unusual-move alerts flagged across the 34-month window.

## Current dashboard snapshot

- **Headline CPI (All Items) (`CPIAUCSL`)**: latest **337.48** (+9.31% since end-2023), range 309.70 to 337.48, currently in **Uptrend** (MA3: 335.97, MA6: 334.54).
- **Core CPI (Ex Food & Energy) (`CPILFESL`)**: latest **339.90** (+8.53% since end-2023), range 314.32 to 339.90, currently in **Uptrend** (MA3: 338.85, MA6: 337.59).
- **Headline PCE Price Index (`PCEPI`)**: latest **132.70** (+8.99% since end-2023), range 122.21 to 132.70, currently in **Uptrend** (MA3: 132.20, MA6: 131.69).
- **Core PCE Price Index (`PCEPILFE`)**: latest **131.31** (+8.80% since end-2023), range 121.20 to 131.31, currently in **Uptrend** (MA3: 130.92, MA6: 130.44).
- **CPI Shelter (`CUSR0000SAH1`)**: latest **433.22** (+11.04% since end-2023), range 392.32 to 433.22, currently in **Uptrend** (MA3: 431.79, MA6: 430.16).
- **CPI Energy (`CPIENGSL`)**: latest **340.20** (+21.17% since end-2023), range 272.68 to 340.20, currently in **Uptrend** (MA3: 333.06, MA6: 328.61).

## Extremes and risk alerts

- **Headline CPI (All Items) period low**: 309.70 on **2024-01-01**.
- **Headline CPI (All Items) period high**: 337.48 on **2026-10-01**.
- **Regime thresholds (CPI Energy Index)**: Low <= **278.906**, High > **284.648**.

## What to watch

- Whether core PCE and core CPI continue decelerating relative to their 6-month trend.
- Whether shelter inflation narrows its gap with headline CPI.

*Data: Federal Reserve Bank of St. Louis (FRED) series CPIAUCSL, CPILFESL, PCEPI, PCEPILFE, CUSR0000SAH1, CPIENGSL. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
