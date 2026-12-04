# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-04)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $83.03 | -1.33 (-1.58%) | $/barrel |
| Brent Crude Oil | $91.47 | -1.47 (-1.58%) | $/barrel |
| Natural Gas | $3.56 | -0.10 (-2.79%) | $/MMBtu |
| Heating Oil | $3.46 | -0.13 (-3.74%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $29.44 | +0.10 (+0.34%) |
| LyondellBasell | LYB | $55.38 | +0.27 (+0.49%) |
| DuPont | DD | $160.72 | +0.45 (+0.28%) |
| Air Products | APD | $318.48 | -5.15 (-1.59%) |
| Linde | LIN | $528.92 | +0.78 (+0.15%) |
| Eastman Chemical | EMN | $61.17 | -0.26 (-0.42%) |
| Celanese | CE | $47.49 | -0.17 (-0.36%) |
| Huntsman | HUN | $9.31 | -0.11 (-1.17%) |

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
