# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-23)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.30 | -3.04 (-3.60%) | $/barrel |
| Brent Crude Oil | $88.41 | -5.49 (-5.85%) | $/barrel |
| Natural Gas | $3.18 | -0.40 (-11.20%) | $/MMBtu |
| Heating Oil | $3.29 | -0.13 (-3.87%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.77 | +0.00 (+0.00%) |
| LyondellBasell | LYB | $46.88 | +0.00 (+0.00%) |
| DuPont | DD | $150.90 | +0.00 (+0.00%) |
| Air Products | APD | $293.06 | +0.00 (+0.00%) |
| Linde | LIN | $503.98 | +0.00 (+0.00%) |
| Eastman Chemical | EMN | $55.66 | +0.00 (+0.00%) |
| Celanese | CE | $44.84 | +0.00 (+0.00%) |
| Huntsman | HUN | $8.00 | +0.00 (+0.00%) |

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
