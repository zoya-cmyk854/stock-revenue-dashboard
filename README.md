# stock-revenue-dashboard
A data analysis project that extracts historical stock price data via the yfinance API and scrapes quarterly revenue data from web sources using BeautifulSoup. The cleaned datasets are combined into interactive dual-axis dashboards comparing stock price trends against revenue performance for Tesla (TSLA) and GameStop (GME).
# Stock Price & Revenue Dashboard: Tesla & GameStop

This project extracts and visualizes historical stock price and revenue data 
for Tesla (TSLA) and GameStop (GME), combining financial API data with 
web-scraped revenue figures into a single interactive dashboard.

## What it does
- Pulls historical stock price data using the `yfinance` library
- Scrapes and cleans quarterly/annual revenue data using `BeautifulSoup`
- Merges price and revenue data into unified DataFrames
- Builds interactive dual-axis charts (stock price + revenue over time) using Plotly

## Tools & Libraries
- Python, pandas
- yfinance
- BeautifulSoup / requests
- Plotly

## Key Insight
Visualizes how stock price movements relate to (or diverge from) actual 
company revenue over time — useful for spotting periods where price 
action was driven by speculation rather than fundamentals (notably GameStop).
