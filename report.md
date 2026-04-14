# Trader Performance vs Bitcoin Market Sentiment

## Objective

This project analyzes whether Bitcoin market sentiment has any measurable relationship with trader behavior and realized performance using Hyperliquid historical trading data and the Bitcoin Fear & Greed Index.

The goal is to understand whether traders perform differently under Fear, Neutral, Greed, Extreme Fear, and Extreme Greed market conditions, and whether sentiment can be used as a useful context layer for smarter trading decisions.

## Datasets Used

### 1. Bitcoin Fear & Greed Index
This dataset contains daily market sentiment information with:
- sentiment score
- sentiment classification
- date

### 2. Hyperliquid Historical Trader Data
This dataset contains trade-level records such as:
- account
- coin
- execution price
- trade size
- side
- timestamp
- direction
- closed PnL
- fee

## Methodology

The project was completed in the following steps:

1. Loaded both datasets into Python using pandas.
2. Cleaned column names and converted data types.
3. Parsed the trade timestamp into a calendar date.
4. Merged the trade data with daily sentiment data using the date field.
5. Created derived features such as:
   - buy/sell flags
   - win/loss flags
   - realized PnL subset
6. Performed sentiment-wise analysis for:
   - total realized PnL
   - average realized PnL
   - median realized PnL
   - win rate
   - average trade size
   - buy ratio
   - fee behavior
7. Exported summary CSV files and visualizations.

## Analysis Approach

Two separate views were used in the analysis:

### Behavior analysis
This used all trade rows to study:
- trade count
- trade direction
- buy/sell bias
- average size
- average fees

### Realized performance analysis
This used only rows where `Closed PnL != 0` to evaluate:
- total realized profit/loss
- average realized PnL
- median realized PnL
- win rate

This separation was necessary because many rows in the trade history represent opening activity and therefore show zero realized PnL.

## Outputs

The repository includes:
- merged dataset
- sentiment-level summary tables
- account-level summary tables
- coin-level summary tables
- visual charts for key comparisons

## Key Questions Answered

This project focuses on answering the following:
- Do traders earn more during Fear or Greed?
- Does win rate change with sentiment?
- Are traders more buy-heavy during Greed?
- Do trade size and fees vary by sentiment regime?
- Which accounts or coins stay profitable across different sentiment conditions?

## Limitations

A few limitations should be noted:
- sentiment data is daily, while trades are intraday
- one order may be split across multiple rows
- correlation does not imply causation
- leverage was not available in the provided historical trade file

## Conclusion

This project treats market sentiment as a contextual feature rather than a standalone signal.

By combining daily sentiment with actual trade outcomes, the analysis helps identify whether trading behavior and profitability are associated with broader market mood, which can be useful for trade filtering, risk management, and strategy refinement.