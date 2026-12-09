# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-09)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $82.18 | +0.59 (+0.72%) | $/barrel |
| Brent Crude Oil | $90.65 | +0.76 (+0.85%) | $/barrel |
| Natural Gas | $3.59 | +0.11 (+3.28%) | $/MMBtu |
| Heating Oil | $3.39 | +0.03 (+0.85%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $28.36 | -0.41 (-1.43%) |
| LyondellBasell | LYB | $53.04 | -0.34 (-0.64%) |
| DuPont | DD | $155.98 | -1.48 (-0.94%) |
| Air Products | APD | $310.55 | -3.48 (-1.11%) |
| Linde | LIN | $517.40 | -4.76 (-0.91%) |
| Eastman Chemical | EMN | $59.54 | -0.30 (-0.50%) |
| Celanese | CE | $45.45 | -0.33 (-0.72%) |
| Huntsman | HUN | $8.72 | -0.14 (-1.58%) |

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
