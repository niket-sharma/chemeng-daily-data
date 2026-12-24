# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-24)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $80.93 | -0.36 (-0.44%) | $/barrel |
| Brent Crude Oil | $88.22 | -2.43 (-2.68%) | $/barrel |
| Natural Gas | $3.12 | -0.42 (-11.80%) | $/MMBtu |
| Heating Oil | $3.17 | -0.12 (-3.52%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $26.06 | +0.33 (+1.28%) |
| LyondellBasell | LYB | $47.13 | +0.33 (+0.71%) |
| DuPont | DD | $151.87 | +0.76 (+0.50%) |
| Air Products | APD | $296.16 | +2.68 (+0.91%) |
| Linde | LIN | $508.25 | +3.55 (+0.70%) |
| Eastman Chemical | EMN | $55.85 | +0.15 (+0.27%) |
| Celanese | CE | $44.53 | -0.20 (-0.45%) |
| Huntsman | HUN | $8.03 | +0.10 (+1.26%) |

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
