# Market data for Atlas

`data/finance.json` holds market prices, news and the economic calendar for the Markets screen in Atlas.
A scheduled GitHub Actions job (`.github/workflows/finance-data.yml`) refreshes it about every 30 minutes
while the US market is open, using `scripts/fetch_finance.py`. `data/watchlist.json` lists extra symbols to fetch.
