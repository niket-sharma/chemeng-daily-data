# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-28)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $80.13 | +0.00 (+0.00%) | $/barrel |
| Brent Crude Oil | $88.02 | +0.00 (+0.00%) | $/barrel |
| Natural Gas | $2.77 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.18 | +0.00 (+0.00%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $26.64 | +0.58 (+2.23%) |
| LyondellBasell | LYB | $47.48 | +0.35 (+0.74%) |
| DuPont | DD | $153.48 | +1.61 (+1.06%) |
| Air Products | APD | $296.69 | +0.53 (+0.18%) |
| Linde | LIN | $510.27 | +2.02 (+0.40%) |
| Eastman Chemical | EMN | $56.32 | +0.47 (+0.84%) |
| Celanese | CE | $44.97 | +0.44 (+0.99%) |
| Huntsman | HUN | $8.25 | +0.22 (+2.74%) |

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
