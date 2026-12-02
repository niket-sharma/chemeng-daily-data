# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-02)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $87.71 | +1.30 (+1.50%) | $/barrel |
| Brent Crude Oil | $96.29 | +1.50 (+1.58%) | $/barrel |
| Natural Gas | $3.52 | +0.04 (+1.12%) | $/MMBtu |
| Heating Oil | $3.82 | +0.07 (+1.82%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $29.61 | -0.30 (-1.00%) |
| LyondellBasell | LYB | $56.97 | -0.41 (-0.71%) |
| DuPont | DD | $157.45 | +2.87 (+1.86%) |
| Air Products | APD | $314.77 | -3.44 (-1.08%) |
| Linde | LIN | $523.75 | -6.59 (-1.24%) |
| Eastman Chemical | EMN | $60.95 | -0.98 (-1.58%) |
| Celanese | CE | $46.68 | -0.77 (-1.62%) |
| Huntsman | HUN | $9.33 | +0.00 (+0.00%) |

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
