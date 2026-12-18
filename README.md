# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-18)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.10 | -0.41 (-0.50%) | $/barrel |
| Brent Crude Oil | $88.09 | -1.57 (-1.75%) | $/barrel |
| Natural Gas | $3.56 | -0.04 (-1.19%) | $/MMBtu |
| Heating Oil | $3.36 | +0.01 (+0.40%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $25.78 | +0.03 (+0.12%) |
| LyondellBasell | LYB | $46.76 | +0.26 (+0.57%) |
| DuPont | DD | $154.51 | +2.40 (+1.58%) |
| Air Products | APD | $290.99 | +2.16 (+0.75%) |
| Linde | LIN | $495.67 | +3.43 (+0.70%) |
| Eastman Chemical | EMN | $54.74 | +0.31 (+0.57%) |
| Celanese | CE | $43.65 | -0.44 (-0.99%) |
| Huntsman | HUN | $7.76 | +0.05 (+0.71%) |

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
