# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-22)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.94 | +0.00 (+0.00%) | $/barrel |
| Brent Crude Oil | $90.61 | +0.00 (+0.00%) | $/barrel |
| Natural Gas | $3.50 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.32 | +0.00 (+0.00%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $26.11 | +0.49 (+1.91%) |
| LyondellBasell | LYB | $47.30 | +0.31 (+0.66%) |
| DuPont | DD | $150.61 | -3.56 (-2.31%) |
| Air Products | APD | $291.09 | +1.77 (+0.61%) |
| Linde | LIN | $500.50 | +6.35 (+1.29%) |
| Eastman Chemical | EMN | $55.48 | +0.94 (+1.72%) |
| Celanese | CE | $44.18 | +0.98 (+2.27%) |
| Huntsman | HUN | $8.21 | +0.53 (+6.90%) |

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
