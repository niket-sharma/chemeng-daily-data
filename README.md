# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-03)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $85.25 | -1.74 (-2.00%) | $/barrel |
| Brent Crude Oil | $90.90 | -4.43 (-4.65%) | $/barrel |
| Natural Gas | $3.55 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.65 | -0.12 (-3.08%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $29.40 | +0.22 (+0.74%) |
| LyondellBasell | LYB | $55.20 | -0.50 (-0.90%) |
| DuPont | DD | $158.15 | +1.35 (+0.86%) |
| Air Products | APD | $324.10 | +3.11 (+0.97%) |
| Linde | LIN | $527.54 | +4.39 (+0.84%) |
| Eastman Chemical | EMN | $61.40 | +0.97 (+1.61%) |
| Celanese | CE | $47.82 | +2.64 (+5.84%) |
| Huntsman | HUN | $9.35 | +0.23 (+2.58%) |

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
