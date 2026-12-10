# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-10)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.99 | -0.30 (-0.36%) | $/barrel |
| Brent Crude Oil | $87.79 | -2.96 (-3.26%) | $/barrel |
| Natural Gas | $3.68 | +0.07 (+1.94%) | $/MMBtu |
| Heating Oil | $3.37 | -0.03 (-0.98%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $28.21 | -0.15 (-0.53%) |
| LyondellBasell | LYB | $53.00 | -0.04 (-0.08%) |
| DuPont | DD | $159.39 | +3.41 (+2.19%) |
| Air Products | APD | $309.02 | -1.53 (-0.49%) |
| Linde | LIN | $519.96 | +2.56 (+0.49%) |
| Eastman Chemical | EMN | $59.92 | +0.38 (+0.64%) |
| Celanese | CE | $46.84 | +1.39 (+3.06%) |
| Huntsman | HUN | $9.00 | +0.28 (+3.21%) |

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
