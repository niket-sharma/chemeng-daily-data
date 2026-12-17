# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-17)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $78.34 | +0.00 (+0.00%) | $/barrel |
| Brent Crude Oil | $86.18 | +0.00 (+0.00%) | $/barrel |
| Natural Gas | $3.90 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.24 | +0.00 (+0.00%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.03 | -0.06 (-0.24%) |
| LyondellBasell | LYB | $44.88 | -1.54 (-3.32%) |
| DuPont | DD | $148.95 | +0.16 (+0.11%) |
| Air Products | APD | $281.89 | -1.48 (-0.52%) |
| Linde | LIN | $487.91 | +0.03 (+0.01%) |
| Eastman Chemical | EMN | $53.35 | -0.48 (-0.89%) |
| Celanese | CE | $40.79 | +0.33 (+0.82%) |
| Huntsman | HUN | $7.22 | -0.18 (-2.43%) |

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
