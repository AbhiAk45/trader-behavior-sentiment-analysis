# trader-behavior-sentiment-analysis

This project analyzes the relationship between trader performance and market sentiment using
Hyperliquid historical trading data and the Bitcoin Fear & Greed Index.

## Datasets
- Hyperliquid historical trader data (transaction-level)
- Bitcoin Fear & Greed Index (daily sentiment)

## Approach
- Converted timestamps and aligned both datasets on daily granularity
- Aggregated trader performance per account per day
- Analyzed profitability, trading activity, and risk exposure under Fear and Greed market conditions
- Identified traders with consistent performance across sentiment regimes

## Key Insights
- Traders are generally more profitable during Greed periods
- Fear periods show higher volatility in trader outcomes
- Trading activity and average trade size increase during Greed
- A subset of traders performs consistently regardless of market sentiment

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- SciPy

## Notes
This analysis is based on realized PnL only and does not include open positions.
