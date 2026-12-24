# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-24)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $80.84 | -3.50 (-4.15%) | $/barrel |
| Brent Crude Oil | $87.79 | -6.11 (-6.51%) | $/barrel |
| Natural Gas | $3.15 | -0.42 (-11.87%) | $/MMBtu |
| Heating Oil | $3.29 | -0.13 (-3.74%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $nan | +nan (+nan%) |
| LyondellBasell | LYB | $46.80 | -0.49 (-1.04%) |
| DuPont | DD | $151.11 | +0.73 (+0.49%) |
| Air Products | APD | $293.48 | +0.10 (+0.03%) |
| Linde | LIN | $504.70 | +2.14 (+0.43%) |
| Eastman Chemical | EMN | $55.70 | -0.10 (-0.18%) |
| Celanese | CE | $44.73 | +1.15 (+2.64%) |
| Huntsman | HUN | $7.93 | +0.00 (+0.00%) |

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
