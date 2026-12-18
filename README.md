# Chemical Commodity Price Tracker

Automated daily tracking of chemical commodity prices and chemical company stocks.

## Latest Prices (Updated: 2026-12-18)

### Energy Commodities

| Commodity | Price | Change (24h) | Unit |
|-----------|-------|--------------|------|
| WTI Crude Oil | $81.51 | +0.00 (+0.00%) | $/barrel |
| Brent Crude Oil | $89.66 | +0.00 (+0.00%) | $/barrel |
| Natural Gas | $3.61 | +0.00 (+0.00%) | $/MMBtu |
| Heating Oil | $3.34 | +0.00 (+0.00%) | $/gallon |

### Chemical Company Stocks

| Company | Ticker | Price | Change (24h) |
|---------|--------|-------|--------------|
| Dow Inc. | DOW | $nan | +nan (+nan%) |
| LyondellBasell | LYB | $46.50 | +1.62 (+3.61%) |
| DuPont | DD | $152.11 | +3.16 (+2.12%) |
| Air Products | APD | $288.83 | +6.94 (+2.46%) |
| Linde | LIN | $492.24 | +4.33 (+0.89%) |
| Eastman Chemical | EMN | $54.43 | +1.08 (+2.02%) |
| Celanese | CE | $44.09 | +3.30 (+8.09%) |
| Huntsman | HUN | $7.71 | +0.49 (+6.79%) |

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
