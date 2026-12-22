# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-22)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $84.42 | +2.48 (+3.03%) | $/barrel |
| Brent Crude Oil | $91.31 | +0.70 (+0.77%) | $/barrel |
| Natural Gas | $3.60 | +0.11 (+3.00%) | $/MMBtu |
| Heating Oil | $3.43 | +0.10 (+3.13%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $26.08 | -0.03 (-0.10%) |
| LyondellBasell | LYB | $47.34 | +0.04 (+0.08%) |
| DuPont | DD | $150.21 | -0.40 (-0.26%) |
| Air Products | APD | $293.65 | +2.56 (+0.88%) |
| Linde | LIN | $502.46 | +1.96 (+0.39%) |
| Eastman Chemical | EMN | $55.67 | +0.19 (+0.35%) |
| Celanese | CE | $43.82 | -0.36 (-0.81%) |
| Huntsman | HUN | $8.00 | -0.21 (-2.56%) |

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
