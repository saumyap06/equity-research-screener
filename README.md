# Equity Research Screener

A Python + Streamlit tool that pulls financial data (from Yahoo Finance) for any listed stock and generates a rule-based BUY / HOLD / SELL call.

## Features
- Company overview and business summary
- Income statement, balance sheet and cash flow statement
- Key financial ratios (P/E, P/B, ROE, ROA, Debt/Equity, margins, growth)
- 5-year price chart with 50-day and 200-day moving averages
- Rule-based call with reasons, scored on ROE, revenue growth, Debt/Equity, P/E and price vs the 200-day average (P/B, ROA and margins are shown but not scored)

## How to run
```
pip install streamlit streamlit-option-menu yfinance pandas
streamlit run streamlit_app.py
```
Enter a ticker (e.g. `BAJFINANCE.NS`, `TCS.NS`) and click Analyze.

## Limitations
- Data comes from Yahoo Finance (unofficial), so it can be delayed, incomplete or rate-limited.
- Thresholds are rules of thumb with equal weights; Debt/Equity is not meaningful for banks and NBFCs.
- This is a first-pass filter, not a research process.

## Disclaimer
Educational/academic project only. Not investment advice.
