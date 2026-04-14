# Trader Performance vs Bitcoin Market Sentiment

This project explores whether Bitcoin market sentiment has any visible relationship with trader behavior and realized performance in Hyperliquid trading data.

The analysis combines two datasets:

1. A daily Bitcoin Fear & Greed dataset containing a sentiment score and sentiment class for each day.
2. A historical Hyperliquid trading dataset containing trade-level execution records such as account, coin, side, timestamp, size, fee, and closed PnL.

The goal was not just to merge the two files, but to check whether traders behave differently under Fear, Greed, Extreme Fear, or Extreme Greed, and whether those changes are reflected in profitability, win rate, trade size, and directional bias.

---

## Project objective

The main objective of this assignment is to study the relationship between market sentiment and trader performance.

More specifically, this notebook tries to answer questions such as:

- Do traders earn more realized PnL during Greed than during Fear?
- Does win rate change across sentiment regimes?
- Are traders more buy-heavy during Greed and more sell-heavy during Fear?
- Do trade size and fee patterns shift with market sentiment?
- Which accounts or coins remain profitable even in weaker sentiment conditions?

This makes sentiment a contextual trading signal rather than a standalone prediction tool.

---

## Datasets used

### 1) Bitcoin Fear & Greed Index
This dataset contains one row per day with the following important fields:

- `timestamp`
- `value`
- `classification`
- `date`

Here, `value` is the numeric sentiment score and `classification` is the sentiment label such as Fear, Greed, Extreme Fear, Neutral, or Extreme Greed.

### 2) Hyperliquid historical trader data
This dataset contains trade-level records with fields such as:

- `Account`
- `Coin`
- `Execution Price`
- `Size Tokens`
- `Size USD`
- `Side`
- `Timestamp IST`
- `Direction`
- `Closed PnL`
- `Fee`

This file includes both opening and closing trade activity. Since many rows have `Closed PnL = 0`, I separated the analysis into:
- **behavior analysis** using all trades
- **realized performance analysis** using only trades where `Closed PnL != 0`

That split is important because zero-PnL rows mostly represent trades that did not realize profit or loss at that moment.

---

## Methodology

The workflow used in this project is straightforward:

1. Load both CSV files using pandas.
2. Clean column names and standardize formats.
3. Convert the trade timestamp into a daily date.
4. Merge the trade data with the sentiment data on `date`.
5. Create analysis features such as:
   - win/loss flag
   - buy/sell flag
   - realized trade flag
6. Compare performance and behavior across sentiment classes.
7. Export summary tables and charts.

Two types of analysis were performed:

### A) Behavior analysis
This uses all rows from the trade dataset to understand:
- trade count
- average trade size
- buy ratio vs sell ratio
- fee patterns

### B) Realized performance analysis
This uses only rows with non-zero `Closed PnL` to evaluate:
- total realized PnL
- average realized PnL
- median realized PnL
- win rate

---

## Repository structure

```bash
.
├── README.md
├── requirements.txt
├── trader-performance-vs-bitcoin-market-sentiment.ipynb
├── report.md
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
├── outputs/
│   ├── merged_trader_sentiment.csv
│   ├── realized_trades_only.csv
│   ├── summary_realized_pnl_by_sentiment.csv
│   ├── summary_behavior_by_sentiment.csv
│   ├── daily_account_summary.csv
│   ├── coin_summary_by_sentiment.csv
│   └── top10_accounts_by_sentiment.csv
└── charts/
    ├── chart_total_realized_pnl_by_sentiment.png
    ├── chart_win_rate_by_sentiment.png
    ├── chart_avg_trade_size_by_sentiment.png
    ├── chart_buy_ratio_by_sentiment.png
    └── chart_realized_pnl_distribution.png
```

---

## Files in this repository

### Notebook
- `trader-performance-vs-bitcoin-market-sentiment.ipynb`  
  Main notebook containing data cleaning, merging, analysis, and visualization.

### Output CSV files
- `merged_trader_sentiment.csv`  
  Full merged dataset with sentiment joined to each trade by date.

- `realized_trades_only.csv`  
  Subset of merged data where `Closed PnL != 0`.

- `summary_realized_pnl_by_sentiment.csv`  
  Realized PnL summary grouped by sentiment class.

- `summary_behavior_by_sentiment.csv`  
  Trade behavior summary grouped by sentiment class.

- `daily_account_summary.csv`  
  Daily realized performance at account level.

- `coin_summary_by_sentiment.csv`  
  Coin-level realized performance by sentiment class.

- `top10_accounts_by_sentiment.csv`  
  Top account performance split by sentiment.

### Chart files
These charts were included to make the output easier to interpret:

- Total realized PnL by sentiment
- Win rate by sentiment
- Average trade size by sentiment
- Buy ratio by sentiment
- Realized PnL distribution by sentiment

---

## Key analysis logic

A few decisions in this project were especially important:

### Why merge on date?
The sentiment dataset is daily, while the trade dataset is intraday. The simplest and most consistent way to align both is to convert trade timestamps into a calendar date and merge on that field.

### Why exclude zero-PnL rows for profitability analysis?
A large number of rows in the historical trade file have zero closed PnL, which usually corresponds to opening activity or rows that did not realize profit/loss at that point. Including them in profitability metrics would dilute the actual signal.

### Why still keep all rows for behavior analysis?
Even when a trade does not realize PnL, it still reflects trader behavior. It helps answer whether traders are more active, more buy-heavy, or taking larger positions during different sentiment regimes.

---

## How to run

### Option 1: Kaggle
Upload both datasets to Kaggle and place the notebook in the same working environment. Then update the file paths in the notebook if needed and run all cells.

### Option 2: Local environment
Install the required libraries:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook
```

Run:

```bash
trader-performance-vs-bitcoin-market-sentiment.ipynb
```

---

## Libraries used

- pandas
- numpy
- matplotlib
- seaborn
- pathlib

---

## What to look at first

If you are opening this repository for review, the best order is:

1. `README.md`
2. The notebook
3. `summary_realized_pnl_by_sentiment.csv`
4. `summary_behavior_by_sentiment.csv`
5. The charts in the `charts/` folder

That gives a quick overview of the idea, the method, and the final outputs.

---

## Limitations

This analysis is useful, but a few limitations should be kept in mind:

- The sentiment signal is daily, while trades happen intraday.
- One order may appear across multiple rows due to split executions.
- Sentiment can be associated with trader performance without necessarily causing it.
- The attached trade file does not include leverage, so the analysis focuses on realized PnL, trade size, direction, fees, accounts, and coins instead.

---

## Final note

This project treats sentiment as a market context feature rather than a standalone trading strategy.

The main value of the analysis is in identifying whether different market moods are associated with changes in profitability, trade direction, and activity patterns. If such patterns are stable, sentiment can be used as an additional layer for risk management or trade filtering.

---

## Author

Prepared as part of an internship screening assignment on trader performance and market sentiment analysis.