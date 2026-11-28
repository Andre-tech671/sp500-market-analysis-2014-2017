# S&P 500 Market Analysis (2014-2017)

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Track](https://img.shields.io/badge/Track-A_Data_Analytics-green.svg)]()

An end-to-end equity market analysis of S&P 500 constituents covering **January 2, 2014 through December 29, 2017**. The project inspects the data, analyzes market-wide and benchmark performance, calculates return and risk statistics, examines trading-volume behavior, validates dashboard calculations independently, and converts the findings into actionable business recommendations.

**Author:** Andrew Philip Nyanjahia  
**Course track:** Track A - Data Analytics  
**Submission:** Week 6

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Results](#key-results)
- [Repository Contents](#repository-contents)
- [Dataset](#dataset)
- [Analysis Framework](#analysis-framework)
- [Selected Benchmark Equities](#selected-benchmark-equities)
- [Methodology](#methodology)
- [Validation and Data Quality](#validation-and-data-quality)
- [Business Insights](#business-insights)
- [Getting Started](#getting-started)
- [Running the Notebook](#running-the-notebook)
- [Viewing the Report](#viewing-the-report)
- [Reproducibility and Assumptions](#reproducibility-and-assumptions)
- [Known Data Considerations](#known-data-considerations)
- [License and Disclaimer](#license-and-disclaimer)

---

## Project Overview

The analysis uses daily OHLCV (open, high, low, close, volume) observations for S&P 500-listed symbols. It combines descriptive statistics, market-wide distributions, time-series performance, moving-average regimes, return-risk calculations, distribution diagnostics, and trading-volume microstructure analysis.

The deliverables are:

1. A reproducible Jupyter notebook containing the analytical workflow.
2. A detailed executive Markdown report.
3. A standalone HTML version of the executive report.
4. A raw historical CSV dataset and a duplicate copy in `RAW/`.

The project is not a buy/sell recommendation system. It is a historical market and risk-analysis case study.

---

## Key Results

The four-year period shows substantial market-wide growth, but benchmark performance is highly uneven.

| Equity | Sector | Total Price Return | Annualized Volatility | Annualized Geometric Return | Return / Volatility |
|---|---|---:|---:|---:|---:|
| AMZN | Consumer Discretionary | +193.86% | 30.00% | 31.18% | 1.04 |
| MSFT | Information Technology | +130.19% | 22.70% | 23.51% | 1.04 |
| AAPL | Information Technology | +114.16% | 23.50% | 21.11% | 0.90 |
| GOOGL | Communication Services | +89.27% | 24.45% | 17.50% | 0.72 |
| JPM | Financials | +83.71% | 21.27% | 16.43% | 0.77 |
| XOM | Energy | -16.23% | 19.05% | -4.38% | -0.23 |

Additional major conclusions:

- The market-wide mean closing price increased from `$76.97` in 2014 to `$98.80` in 2017, while the median increased from `$59.46` to `$72.37`.
- The six benchmark equities showed very different risk-adjusted outcomes.
- AMZN had the strongest return but also the highest volatility.
- MSFT matched AMZN's Return/Volatility ratio while operating at lower volatility.
- GOOGL and AMZN showed the strongest evidence of fat-tailed return distributions.
- Share turnover declined across all six benchmarks, although price increases may account for much of the change in share counts.
- High-volume days are associated with larger price movement but not with a consistent positive or negative direction.

---

## Repository Contents

| File or folder | Purpose |
|---|---|
| [`Week_6_Andrew_Philip_Nyanjahia_Track_A_Data_Analytics.ipynb`](./Week_6_Andrew_Philip_Nyanjahia_Track_A_Data_Analytics.ipynb) | Main Jupyter notebook with the complete step-by-step analysis |
| [`S&P 500 Market Analysis (2014-2017) - Executive Report & Business Insights (Track A).md`](./S&P%20500%20Market%20Analysis%20(2014-2017)%20-%20Executive%20Report%20%26%20Business%20Insights%20(Track%20A).md) | Detailed executive report and recommendation framework |
| [`SP500MarketAnalysis_20142017_ExecutiveReportB.html`](./SP500MarketAnalysis_20142017_ExecutiveReportB.html) | Standalone HTML executive-report export |
| [`S&P 500 Stock Prices 2014-2017.csv`](./S&P%20500%20Stock%20Prices%202014-2017.csv) | Primary daily OHLCV dataset |
| [`RAW/`](./RAW/) | Original/raw source copy of the dataset |
| [`README.md`](./README.md) | Project documentation |

---

## Dataset

### Coverage

| Attribute | Value |
|---|---:|
| Date range | 2014-01-02 to 2017-12-29 |
| Trading dates | 1,007 |
| Distinct symbols | 505 |
| Complete-history symbols | 479 |
| Partial-history symbols | 26 |
| Total rows | 497,472 |
| Duplicate `(symbol, date)` pairs | 0 |

The complete-history universe contains 479 symbols with observations on all 1,007 dates. The 26 partial histories reflect additions, removals, corporate actions, or ticker changes within the period.

### Schema

| Column | Data type | Description |
|---|---|---|
| `symbol` | String | Equity ticker symbol |
| `date` | Date | Trading date |
| `open` | Float | Opening price |
| `high` | Float | Intraday highest price |
| `low` | Float | Intraday lowest price |
| `close` | Float | Closing price |
| `volume` | Integer | Shares traded during the session |

The primary CSV and the copy in `RAW/` contain the same historical data for this submission.

---

## Analysis Framework

The notebook and executive report use a four-page analytical structure.

### Page 1 - Market Overview

- Universe size and active-symbol counts
- Annual mean, median, minimum, and maximum close
- Mean-versus-median distribution effects
- Aggregate trading-volume trends
- S&P 500 constituent dynamics

### Page 2 - Stock Price Performance

- Base-100 normalized price indexes
- Unadjusted historical closing prices
- 20-day and 50-day simple moving averages
- Golden-cross and death-cross regimes
- Intraday high-low trading ranges

### Page 3 - Returns and Volatility

- Simple daily and continuous log returns
- Arithmetic and geometric daily/annualized returns
- Volatility scaled with `sqrt(252)`
- Return/Volatility efficiency
- Distribution skewness and excess kurtosis
- Benchmark risk-return comparison

### Page 4 - Trading Volume

- Average and median trading volume
- Annual share turnover
- Volume share by selected benchmark
- Log-volume relationships with return and range
- Signed return versus volume correlation
- Extreme volume-decile behavior

---

## Selected Benchmark Equities

| Ticker | Company | Sector |
|---|---|---|
| AAPL | Apple Inc. | Information Technology |
| MSFT | Microsoft Corp. | Information Technology |
| AMZN | Amazon.com Inc. | Consumer Discretionary |
| GOOGL | Alphabet Inc. | Communication Services |
| JPM | JPMorgan Chase & Co. | Financials |
| XOM | Exxon Mobil Corp. | Energy |

These equities provide sector and risk-profile diversity while keeping the detailed charts manageable.

---

## Methodology

### Simple return

```text
r_t = P_t / P_(t-1) - 1
```

### Continuous log return

```text
R_t = ln(P_t / P_(t-1))
```

### Base-100 index

```text
Index_t = (P_t / P_0) * 100
```

### Annualized volatility

```text
Annualized volatility = Daily standard deviation * sqrt(252)
```

The value `252` represents a conventional annualized trading-day count.

### Annualized geometric return

```text
Annualized geometric return = (1 + Mean daily geometric return)^252 - 1
```

### Moving averages

- `SMA_20`: trailing 20-session simple moving average
- `SMA_50`: trailing 50-session simple moving average
- A warm-up period is required before moving averages become fully populated

### Distribution diagnostics

- Skewness identifies asymmetry in the return distribution.
- Excess kurtosis identifies tail heaviness relative to a normal distribution.
- Higher positive skewness or kurtosis indicates non-normal, event-sensitive risk patterns.

---

## Validation and Data Quality

The report documents a five-pillar independent validation audit.

1. **Core calculation verification:** Raw recomputation of volatility, Base-100 values, and volume shares.
2. **Filter verification:** Symbol normalization and inclusive date boundaries.
3. **Return verification:** Discrete and log-return reconciliation with zero invalid benchmark return steps.
4. **SMA verification:** 19 and 49 leading values for the 20-day and 50-day indicators, respectively.
5. **Source discrepancy verification:** Duplicate detection and investigation of active symbol counts and price conventions.

Validation outcomes documented in the report include:

- 479 symbols have complete one-row-per-date histories.
- 26 symbols have partial histories.
- AMZN's annualized volatility recomputes to approximately 30.00%.
- The benchmark subset contains 6,042 symbol-date rows, with one baseline NaN per ticker before return calculations.
- Base-100 indexing matches the reported benchmark ending values.
- No duplicate `(symbol, date)` pairs were found.

---

## Business Insights

The executive report highlights six findings:

1. Growth was concentrated in technology and financials while energy lagged.
2. Volatility drag reduces compounded wealth relative to arithmetic return.
3. Equity returns exhibit fat tails and skewness that normal risk models can underestimate.
4. Rising nominal prices compress share turnover without necessarily reducing dollar liquidity.
5. Volume spikes signal price-range expansion more strongly than direction.
6. Right-skewed market averages can obscure the broader constituent experience.

The report then maps these findings to stakeholder actions for portfolio management, risk management, execution, and business intelligence.

---

## Getting Started

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- Internet access for the notebook's original Google Drive loading cell

For local execution, install the core analysis packages:

```bash
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy matplotlib plotly ipython
```

If using Conda:

```bash
conda create -n sp500-analysis python=3.11
conda activate sp500-analysis
conda install jupyter pandas numpy matplotlib plotly ipython
```

---

## Running the Notebook

Clone or download this project, open a terminal in the project folder, and start Jupyter:

```bash
jupyter notebook
```

Then open:

```text
Week_6_Andrew_Philip_Nyanjahia_Track_A_Data_Analytics.ipynb
```

### Local data loading

For a local, offline-friendly workflow, change or supplement the notebook's Google Drive loading cell with:

```python
import pandas as pd

df = pd.read_csv("S&P 500 Stock Prices 2014-2017.csv")
df["date"] = pd.to_datetime(df["date"])
df.head()
```

The notebook's original workflow downloads the CSV using a Google Drive file ID. The repository copy allows the same analysis to run without depending on that external link.

---

## Viewing the Report

### Markdown report

Open the executive report Markdown file directly in VS Code, GitHub, or a Markdown viewer.

### HTML report

Open `SP500MarketAnalysis_20142017_ExecutiveReportB.html` in any modern browser. No web server is required.

---

## Reproducibility and Assumptions

- Dates are parsed as calendar trading dates.
- Annualized measures use 252 trading days.
- Volatility is calculated from historical daily simple returns.
- The selected benchmark close series is treated as unadjusted historical close data.
- Base-100 comparisons use the first available benchmark close on January 2, 2014.
- Partial-history symbols may enter or leave the active universe at different dates.
- Moving averages are calculated after sorting symbol-date observations and before optional post-calculation filtering.
- Reported geometric returns and risk ratios describe the historical sample, not future performance.

---

## Known Data Considerations

- Close and volume values contain no blank entries in the current CSV.
- The source contains 11 blank `open`, 8 blank `high`, and 8 blank `low` values.
- The report's statement of "zero missing values in primary price fields" should be interpreted in the context of complete close-price coverage; it does not mean every OHLC field is complete.
- Prices are historical/unadjusted values unless otherwise stated.
- Corporate actions and changes in the symbol universe can cause apparent gaps or transitions.
- Stock splits may make nominal price comparisons sensitive to units and historical conventions.
- Share volume is not directly comparable across nominal share prices without considering dollar-denominated turnover.
- Excess kurtosis is `kurtosis - 3` relative to a normal distribution in the reporting interpretation.

---

## License and Disclaimer

No explicit software license or data redistribution license is included in this repository. Reuse of the source dataset or derived materials should follow the rights and terms of the original data provider.

This project is for educational and analytical purposes only. Historical performance does not guarantee future results. The findings, thresholds, and recommendations in the report are not investment, trading, accounting, tax, or legal advice.
