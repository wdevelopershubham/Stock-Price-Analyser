# Stock Price Analysis

Analysis of Apple (AAPL) and Microsoft (MSFT) stock prices over five years
using Pandas time series tools.

## What it does
- Downloads price data with yfinance
- Uses dates as the DataFrame index
- Plots daily, weekly and monthly closing prices
- Calculates 20-day and 200-day moving averages
- Compares trading volume

## Findings (data up to 29 December 2026)
- Apple grew more than Microsoft.
- Biggest fall: Apple 33.4%, Microsoft 36.4%.
- Both closed above their 20-day and 200-day averages.
- Apple traded about 2.3 times as many shares per day on average.

## How to run
    pip install notebook yfinance pandas matplotlib
    python -m notebook

Then open the notebook and run all cells.

Project idea: https://roadmap.sh/projects/stock-price-time-series
