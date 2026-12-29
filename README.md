# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-29)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $78.74 | -1.15 (-1.44%) | $/barrel |
| Brent Crude Oil | $86.91 | -3.24 (-3.59%) | $/barrel |
| Natural Gas | $2.78 | -0.20 (-6.86%) | $/MMBtu |
| Heating Oil | $3.09 | -0.06 (-1.86%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $26.91 | +0.27 (+0.99%) |
| LyondellBasell | LYB | $48.40 | +0.92 (+1.93%) |
| DuPont | DD | $153.23 | -0.25 (-0.16%) |
| Air Products | APD | $297.15 | +0.46 (+0.16%) |
| Linde | LIN | $511.96 | +1.69 (+0.33%) |
| Eastman Chemical | EMN | $56.78 | +0.46 (+0.82%) |
| Celanese | CE | $44.62 | -0.35 (-0.78%) |
| Huntsman | HUN | $8.21 | -0.04 (-0.48%) |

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
