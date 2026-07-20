# Gold Price Analysis with SQL & Python

Real-world analysis of COMEX gold futures (GC=F) using SQL queries inside Python.

## What This Project Does
- Downloads 2 years of daily gold price data automatically
- Stores it in a SQL database
- Analyzes monthly trends, price volatility, and moving averages
- Identifies the 2026 gold correction: $938 drop from Feb to July peak

## Key Findings
| Period | Avg Close | Notable Event |
|--------|-----------|---------------|
| Feb 2026 | $5,011 | Peak rally |
| Jun 2026 | $4,234 | -$355 monthly drop |
| Jul 2026 | $4,073 | Continued decline |

## Tools Used
- Python (Pandas, yfinance, matplotlib)
- SQLite (in-memory SQL database)
- Jupyter Notebook

## How to Run
1. Open `Gold_Analysis.ipynb` in Google Colab or Jupyter
2. Run all cells sequentially
3. Data downloads automatically — no manual files needed

## Author
Khayyam — Data Analyst | Caspian Energy & Commodities Focus
