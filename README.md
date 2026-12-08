# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-08)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.30 | +0.00 (+0.00%) | $/barrel |
| Brent Crude Oil | $89.69 | +0.00 (+0.00%) | $/barrel |
| Natural Gas | $3.51 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.35 | +0.00 (+0.00%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $28.77 | -0.67 (-2.28%) |
| LyondellBasell | LYB | $53.38 | -2.00 (-3.61%) |
| DuPont | DD | $157.46 | -3.26 (-2.03%) |
| Air Products | APD | $314.03 | -4.45 (-1.40%) |
| Linde | LIN | $522.16 | -6.76 (-1.28%) |
| Eastman Chemical | EMN | $59.84 | -1.33 (-2.17%) |
| Celanese | CE | $45.78 | -1.71 (-3.60%) |
| Huntsman | HUN | $8.86 | -0.45 (-4.83%) |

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
