# Fund risk check

What happens to the risk of a balanced fund if nobody rebalances it for 12 years?

**Tools:** Python, pandas, NumPy, Matplotlib, yfinance, SQL (SQLite), Excel

**[Open the full notebook](fund_risk_check.ipynb)** to see the code, charts and conclusions.

This Jupyter notebook checks a **fictional** £1m fund, using real prices from Yahoo Finance. The fund buys shares, bonds, gold and cash in January 2015 and never trades again. On 24 December 2026 it is over two of its own limits.

![Shares as a percentage of the fund, compared with the 65% limit](images/equity_weight.png)

## Results on 24 December 2026

**Value at Risk (VaR)** is the loss that the fund should exceed on only about 1 day in 100. An **exception** is a day when the loss was bigger than VaR.

| Measure | Result | Limit | Status |
|---|---|---|---|
| Fund value | £2.83m | | |
| 1-day 99% Value at Risk (VaR) | £41.0k, 1.45% of the fund | 2% | OK |
| Shares (equity) | 75.0% of the fund | 65% | **BREACH** |
| Largest company (AstraZeneca) | 12.5% of the fund | 10% | **BREACH** |
| VaR backtest | 42 exceptions in 3,028 days, about 30 expected | | VaR a little too low |

## What the results show

- **Doing nothing also changes the risk.** The fund never made a trade, but shares grew from 54% to 75% of it, because they grew faster than bonds. With the launch weights, VaR today would be 1.04% instead of 1.45%, so VaR is about 40% higher because the fund was never rebalanced.
- **I would not trust VaR on its own.** Losses were bigger than VaR on 42 days, and I expected about 30. Ten of those days were in 2020, when Covid hit the markets. VaR then stayed over its 2% limit for 486 trading days in a row, from 27 March 2020 to 28 February 2022. Another seven days were in 2025, four of them in early April, after the US announced new tariffs.
- **What I would do next.** I would report both breaches and move at least £283k from shares to bonds, including about £71k of AstraZeneca. After that, I would check the limits every day and rebalance every quarter.
- **The growth does not show skill.** I chose the holdings already knowing how they had done.

![Next-day profit or loss compared with VaR](images/var_backtest.png)

## How it works

1. Download daily prices and the GBP/USD rate, then check for missing prices and very large moves.
2. Convert everything to pounds and value the fund on each London trading day.
3. Calculate 1-day 99% VaR with historical simulation: apply the last 500 days of returns to today's holdings.
4. Backtest VaR: compare each day's VaR with the next day's profit or loss.
5. Compare the fund with its limits every day.
6. Check the results with four short SQL queries and save an Excel report.

## A data error to know about

Yahoo's adjusted prices make the AstraZeneca and Shell dividends 100 times too small, because pounds are read as pence. One gilt dividend is also counted twice. The notebook corrects this with `repair=True`. Without the correction, the fund value would be £2.61m instead of £2.83m, and the AstraZeneca breach would be missed (9.4% instead of 12.5%).

## How to run

```
pip install -r requirements.txt
jupyter notebook fund_risk_check.ipynb
```

Then choose **Run > Run All Cells**. You need an internet connection. If Yahoo does not send all the prices, the notebook stops and tells you to try again. The notebook downloads prices up to 24 December 2026, then saves `risk_report.xlsx` and a copy of the prices in `prices.csv`.

The conclusions are written for 24 December 2026, so check them again if you change `end_date` in the first code cell.

Tested with Python 3.14, pandas 3.0 and 3.1, and yfinance 1.9.

## Limitations

- There are no trades, costs or rebalancing. Dividends are assumed to be reinvested, and cash earns no interest.
- VaR assumes that the next day will be similar to the last 500 days. It does not show how big a loss beyond VaR could be.
- London and New York close at different times, so the prices are not from exactly the same moment.

Built with an AI coding assistant (Claude Code) and VS Code.

This is a study project with a fictional fund. It is not investment advice.
