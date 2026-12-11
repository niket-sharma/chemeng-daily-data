# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-11)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $79.20 | -2.71 (-3.31%) | $/barrel |
| Brent Crude Oil | $87.37 | -2.81 (-3.12%) | $/barrel |
| Natural Gas | $4.03 | +0.06 (+1.43%) | $/MMBtu |
| Heating Oil | $3.25 | -0.10 (-2.88%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $27.01 | -1.20 (-4.25%) |
| LyondellBasell | LYB | $50.40 | -2.60 (-4.91%) |
| DuPont | DD | $152.06 | -7.33 (-4.60%) |
| Air Products | APD | $297.83 | -11.19 (-3.62%) |
| Linde | LIN | $507.98 | -11.98 (-2.30%) |
| Eastman Chemical | EMN | $56.36 | -3.56 (-5.94%) |
| Celanese | CE | $43.34 | -3.50 (-7.47%) |
| Huntsman | HUN | $8.08 | -0.92 (-10.22%) |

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
