# Verification report: "I Let Evolution Design a Retirement Portfolio"

*Generated automatically by the simulation on 2026-11-23. Every number below was computed from the raw data; nothing was typed by hand.*

> This is an experiment on historical US data, not financial advice.

## Result

![winner](winner.png)

The evolved portfolio (**US Stocks 8%, Small Caps 43%, Corp Bonds 18%, Real Estate 3%, Gold 28%**) could have paid **5.11%** of the starting balance every year, raised with inflation, for 30 years, in every retirement that started between 1928 and 1996. On $1,000,000 that is **$51,146 a year**. Its hardest start year is 1937.

| Portfolio | Worst-case rate | On $1M / year | Hardest start year | Retirements failed at 4% |
|---|---|---|---|---|
| 100% Stocks | 3.49% | $34,932 | 1929 | 5 of 69 |
| Classic 60/40 | 3.73% | $37,313 | 1966 | 4 of 69 |
| All Cash | 2.21% | $22,135 | 1941 | 55 of 69 |
| All Gold | 1.30% | $13,040 | 1981 | 44 of 69 |
| Golden Butterfly | 4.32% | $43,161 | 1937 | 0 of 69 |
| **Evolved** | 5.11% | $51,146 | 1937 | 0 of 69 |

![every retirement](retirements.png)

**Trade-off:** the evolved portfolio is built for the worst case, not the average. In 31 of the 69 retirements, 100% stocks could have paid more (median 7.66% vs 7.65% for the evolved portfolio). What it buys is a higher floor: its worst retirement pays 5.11% against 3.49% for 100% stocks.

## Data

- **Source:** Aswath Damodaran (NYU Stern), *Historical Returns on Stocks, Bonds and Bills*: https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html (spreadsheet: https://www.stern.nyu.edu/~adamodar/pc/datasets/histretSP.xls)
- **Years:** 1928–2025, annual. Seven assets: S&P 500 (with dividends), US small caps (bottom size decile), 3-month T-bill, 10-year Treasury bond, Baa corporate bond, real estate (home prices), gold.
- **Inflation:** CPI-U (Damodaran's 'Nominal vs Real Data' sheet). Real return = (1 + nominal) / (1 + inflation) − 1.
- **Integrity check:** the data files were rebuilt from `histretSP.xls` (SHA-256 starts `28b8110916a15a4d`). 686 return values compared, **0 mismatches**; 98 inflation values compared, **0 mismatches**.

## Method

- A portfolio is 100 one-percent points spread over the 7 assets (1,705,904,746 possible portfolios).
- Each portfolio lives through all 69 overlapping 30-year retirements (start years 1928–1996). The same real withdrawal is taken at the start of each year, and the portfolio is rebalanced to its weights once a year. No fees or taxes.
- **Score** = the highest withdrawal rate that never runs out in *any* of those retirements (the worst-case safe withdrawal rate, known as SAFEMAX). For one retirement the maximum rate has an exact formula: 1 ÷ Σₖ (1 ÷ growth of $1 by year k). The score is the minimum over all retirements.
- **Search:** a genetic algorithm with 60 portfolios and 40 generations. The top half breed (each weight taken from one parent, then rescaled to 100), the 2 best survive unchanged, children are mutated with probability ½ (1–10 points moved between assets), and 6 newcomers arrive each generation (3 random, 3 'organized'). Random seed 7.

![evolution](evolution.png)

## Checks

**1. The scoring formula matches a year-by-year simulation.** Withdrawing exactly 5.11% leaves a worst final balance of 1.10e-15 (zero, up to rounding). Withdrawing 0.01 points more makes at least one retirement run out (worst final balance -0.0104).

**2. Brute force agrees.** All 230,230 portfolios on a 5% grid were tested. The best is US Stocks 10%, Small Caps 35%, Corp Bonds 15%, Real Estate 15%, Gold 25% at 5.08%. The evolved portfolio scores 5.11% (≥ the grid's best), finding the same region at finer resolution.

**3. The answer is stable across random starts.**

| Seed | Worst-case rate | Portfolio |
|---|---|---|
| 0 | 5.12% | US Stocks 9%, Small Caps 41%, Corp Bonds 18%, Real Estate 5%, Gold 27% |
| 1 | 5.12% | US Stocks 9%, Small Caps 41%, Corp Bonds 18%, Real Estate 5%, Gold 27% |
| 2 | 5.11% | US Stocks 12%, Small Caps 39%, Corp Bonds 19%, Real Estate 4%, Gold 26% |
| 3 | 5.11% | US Stocks 12%, Small Caps 39%, Corp Bonds 21%, Real Estate 2%, Gold 26% |
| 4 | 5.11% | US Stocks 10%, Small Caps 41%, Corp Bonds 21%, Real Estate 1%, Gold 27% |
| 5 | 5.11% | US Stocks 11%, Small Caps 41%, Corp Bonds 17%, Real Estate 4%, Gold 27% |
| 6 | 5.11% | US Stocks 8%, Small Caps 43%, Corp Bonds 19%, Real Estate 2%, Gold 28% |
| 7 | 5.11% | US Stocks 8%, Small Caps 43%, Corp Bonds 18%, Real Estate 3%, Gold 28% |

**4. Search-space size.** 1,705,904,746 portfolios at 63 µs each on this machine ≈ 30 hours to test all of them.

**5. Each asset alone, and swap tests.**

| Asset alone | Worst-case rate | Retirements failed at 4% |
|---|---|---|
| US Stocks | 3.49% | 5 of 69 |
| Small Caps | 2.37% | 4 of 69 |
| Cash | 2.21% | 55 of 69 |
| Gov Bonds | 2.41% | 42 of 69 |
| Corp Bonds | 3.08% | 30 of 69 |
| Real Estate | 3.16% | 49 of 69 |
| Gold | 1.30% | 44 of 69 |

| Swap (point for point, in the evolved portfolio) | Worst-case rate |
|---|---|
| gold -> US stocks | 3.54% |
| gold -> gov bonds | 3.60% |
| small caps -> US stocks | 4.11% |

Correlation of real annual returns, gold vs. US stocks: -0.07.

**6. Hold-out test (overfitting).** Evolution was run again using only retirements that started before 1965, then scored on retirements starting 1965–1996, which it never saw.

| Portfolio | Trained years (pre-1965) | Unseen years (1965+) |
|---|---|---|
| evolved on pre-1965 starts (Small Caps 49%, Corp Bonds 27%, Real Estate 24%) | 5.72% | 3.60% |
| 100% Stocks (US Stocks 100%) | 3.49% | 3.86% |
| Classic 60/40 (US Stocks 60%, Gov Bonds 40%) | 4.11% | 3.73% |
| All Cash (Cash 100%) | 2.21% | 3.51% |
| All Gold (Gold 100%) | 1.85% | 1.30% |
| Golden Butterfly (US Stocks 20%, Small Caps 20%, Cash 20%, Gov Bonds 20%, Gold 20%) | 4.32% | 4.96% |

The evolved portfolio overfits: it is best on the years it learned from and worse than simple portfolios on the years it did not see.

**7. Stress tests.**

| Scenario | Result |
|---|---|
| 0.5%/yr fees on everything | evolved portfolio 4.88%; 100% stocks 3.31% |
| small caps -3%/yr (re-evolved) | 4.65%: US Stocks 35%, Small Caps 17%, Corp Bonds 27%, Real Estate 6%, Gold 15% |
| gold = cash before 1975 (re-evolved) | 4.28%: US Stocks 23%, Small Caps 8%, Corp Bonds 48%, Gold 21% |
| both realistic (re-evolved) | 4.17%: US Stocks 40%, Small Caps 5%, Corp Bonds 28%, Gold 27% |
| 1946-2025 only (re-evolved) | 5.81%: US Stocks 61%, Small Caps 7%, Corp Bonds 1%, Gold 31% |

Gold stays in every re-evolved portfolio (15–31%). The large small-cap weight does not survive realistic assumptions.

## Limitations

- One country (US) and one history; the 69 retirements overlap heavily, so they are far from 69 independent tests.
- Annual data only; withdrawals once a year; no fees, taxes or trading costs (except in stress tests).
- "Small caps" are the smallest 10% of US stocks, which were hard and costly to trade in the early decades.
- Gold's price was fixed by the US government from 1934 to 1971, and private ownership of gold bullion was illegal in the US from 1933 to Dec 31, 1974.
- Real estate is a home-price index without rent.
- Past returns do not predict future returns. This is an experiment, not advice.

## How to check this

Everything here can be checked without our code:

- **The data** is public: Aswath Damodaran's `histretSP.xls` (NYU Stern), edition covering 1928–2025.
- **The rules** are listed above: 30-year retirements starting every year 1928–1996, the same inflation-adjusted withdrawal taken at the start of each year, rebalanced once a year, no fees or taxes.
- **Every number** in this report is in `results.json`, so you can rebuild any row in a spreadsheet using the weights above.
- Found something that doesn't add up? Leave a comment under the video.

## Files in this repository

- `index.html`: this report as a web page (the same content as this README, with the charts)
- `results.json`: every number in the report, machine-readable
