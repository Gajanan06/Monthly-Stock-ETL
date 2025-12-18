# Monthly Stock ETL & Analytics Pipeline

Stock Market Data Engineering Assignment  
Daily Data → Monthly Aggregation → Technical Indicators → Partitioned Outputs

---

## Assignment Overview
This repository contains the solution for the **Data Engineering Intern Hiring Assignment** at **Fam (formerly FamPay)**.

The objective is to transform **daily stock price data** into **monthly aggregates** and compute commonly used **technical indicators** using **Python and Pandas**, following clean and efficient data engineering practices.

---

## Dataset Description
- **Input file:** `output_file.csv`
- **Duration:** 2 years of daily data
- **Tickers (10):** AAPL, AMD, AMZN, AVGO, CSCO, MSFT, NFLX, PEP, TMUS, TSLA
- **Schema:** date, volume, open, high, low, close, adjclose, ticker


---

## Solution Approach

Daily prices are resampled to **monthly frequency** using standard financial logic:
- **Open:** First trading day of the month  
- **Close:** Last trading day of the month  
- **High:** Maximum price during the month  
- **Low:** Minimum price during the month   

This ensures accurate financial representation without averaging price values.

---

## Technical Indicators
All indicators are calculated using **monthly closing prices**:
- **Simple Moving Average:** SMA 10, SMA 20  
- **Exponential Moving Average:** EMA 10, EMA 20  

Indicators are implemented using Pandas rolling and exponential window functions, without relying on third-party technical analysis libraries.

---

## Output Files
The processed data is partitioned into **10 separate CSV files**, one per stock symbol, stored under the `results/` directory:
- results/result_AAPL.csv
- results/result_AMD.csv
- results/result_AMZN.csv
- results/result_AVGO.csv
- results/result_CSCO.csv
- results/result_MSFT.csv
- results/result_NFLX.csv
- results/result_PEP.csv
- results/result_TMUS.csv
- results/result_TSLA.csv

Each file contains **24 rows**, representing 24 months of data, along with OHLC values and technical indicators.

---

## Validation
- Monthly OHLC values were cross-checked against raw daily data for sample months to verify:
  - First and last trading day logic
  - Monthly high and low correctness
- SMA and EMA formulas were validated against standard financial references.
- Initial `NaN` values in indicator columns are expected due to rolling window sizes.

---

## Code Structure & Vectorization
- The solution is implemented in a **modular structure**, separating calculation logic from file output.
- All transformations use **vectorized Pandas operations** (`resample`, `agg`, `rolling`, `ewm`).
- No row-wise loops or third-party libraries are used.

---

## How to Run
1. Clone the repository  
2. Ensure Python and Pandas are installed  
3. Open the notebook:
```
monthly_stock_etl.ipynb
```
4. Run all cells to generate the output CSV files

---

## Practical Assumptions
- The dataset contains sufficient trading data to form **24 complete months** per ticker.
- Monthly open and close prices are derived from the first and last available trading days.
- Initial `NaN` values in SMA and EMA indicators are expected and correct.
- Each stock symbol is processed independently using the same logic.

---

## Conclusion
This project demonstrates a clean and accurate **data engineering pipeline** for time-series financial data, covering aggregation, indicator computation, validation, and structured outputs using efficient Pandas operations.


