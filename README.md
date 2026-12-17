# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-17)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $80.69 | +2.35 (+3.00%) | $/barrel |
| Brent Crude Oil | $87.21 | +1.03 (+1.20%) | $/barrel |
| Natural Gas | $3.62 | -0.28 (-7.19%) | $/MMBtu |
| Heating Oil | $3.34 | +0.10 (+2.99%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.75 | +0.72 (+2.90%) |
| LyondellBasell | LYB | $46.78 | +1.90 (+4.24%) |
| DuPont | DD | $152.15 | +3.20 (+2.15%) |
| Air Products | APD | $285.00 | +3.11 (+1.10%) |
| Linde | LIN | $490.60 | +2.69 (+0.55%) |
| Eastman Chemical | EMN | $54.24 | +0.89 (+1.67%) |
| Celanese | CE | $43.92 | +3.13 (+7.67%) |
| Huntsman | HUN | $7.64 | +0.42 (+5.75%) |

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
