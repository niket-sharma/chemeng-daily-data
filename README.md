# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-15)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $76.72 | -0.80 (-1.03%) | $/barrel |
| Brent Crude Oil | $82.25 | -2.53 (-2.98%) | $/barrel |
| Natural Gas | $3.90 | -0.04 (-1.09%) | $/MMBtu |
| Heating Oil | $3.14 | -0.02 (-0.64%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.48 | -0.13 (-0.51%) |
| LyondellBasell | LYB | $46.69 | -0.72 (-1.52%) |
| DuPont | DD | $151.24 | -3.54 (-2.29%) |
| Air Products | APD | $291.97 | -2.35 (-0.80%) |
| Linde | LIN | $500.69 | -3.87 (-0.77%) |
| Eastman Chemical | EMN | $54.76 | -0.57 (-1.03%) |
| Celanese | CE | $41.56 | -0.07 (-0.17%) |
| Huntsman | HUN | $7.52 | -0.23 (-2.97%) |

## Data Sources

- **Yahoo Finance** - Stock prices and commodity futures
- **FRED** - Federal Reserve Economic Data (when API key configured)
- **Alpha Vantage** - Additional commodity data (when API key configured)

## Project Structure

```
chemeng-daily-data/
├── data/
│   ├── prices/        # Category-specific historical data
│   ├── latest/        # Today's snapshot
│   └── historical/    # Daily archives by month
├── scripts/
│   ├── collectors/    # Data source collectors
│   └── daily_price_update.py
├── visualizations/    # Generated charts
└── logs/              # Update logs
```

## Setup

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. (Optional) Set API keys for additional data sources:
   - `FRED_API_KEY` - Get from https://fred.stlouisfed.org/docs/api/api_key.html
   - `ALPHA_VANTAGE_API_KEY` - Get from https://www.alphavantage.co/support/#api-key

## Automation

This repository updates daily via:
- **GitHub Actions** - Runs at 2 PM UTC
- **Local cron job** - Runs at midnight local time

---

*Data is collected for educational and research purposes.*
