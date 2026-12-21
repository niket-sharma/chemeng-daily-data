# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-21)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.36 | +0.00 (+0.00%) | $/barrel |
| Brent Crude Oil | $88.39 | +0.00 (+0.00%) | $/barrel |
| Natural Gas | $3.51 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.38 | +0.00 (+0.00%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.62 | -0.13 (-0.50%) |
| LyondellBasell | LYB | $46.99 | +0.49 (+1.05%) |
| DuPont | DD | $154.17 | +2.06 (+1.35%) |
| Air Products | APD | $289.32 | +0.49 (+0.17%) |
| Linde | LIN | $494.15 | +1.91 (+0.39%) |
| Eastman Chemical | EMN | $54.54 | +0.11 (+0.20%) |
| Celanese | CE | $43.20 | -0.89 (-2.02%) |
| Huntsman | HUN | $7.68 | -0.03 (-0.39%) |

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
