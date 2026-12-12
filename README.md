# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-12)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $77.20 | -4.71 (-5.75%) | $/barrel |
| Brent Crude Oil | $84.77 | -5.41 (-6.00%) | $/barrel |
| Natural Gas | $3.97 | -0.00 (-0.08%) | $/MMBtu |
| Heating Oil | $3.22 | -0.13 (-3.90%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.61 | -1.40 (-5.18%) |
| LyondellBasell | LYB | $47.41 | -2.99 (-5.93%) |
| DuPont | DD | $154.78 | +2.72 (+1.79%) |
| Air Products | APD | $294.32 | -3.51 (-1.18%) |
| Linde | LIN | $504.56 | -3.42 (-0.67%) |
| Eastman Chemical | EMN | $56.18 | -0.18 (-0.32%) |
| Celanese | CE | $41.63 | -1.71 (-3.95%) |
| Huntsman | HUN | $7.75 | -0.33 (-4.08%) |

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
