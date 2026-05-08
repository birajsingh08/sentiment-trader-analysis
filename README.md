# Sentiment vs Trader Performance Analysis

This project analyzes how Bitcoin market sentiment (Fear/Greed) relates to trader performance using Hyperliquid historical trade data.

## Contents

- `sentiment_trader_analysis.ipynb`: notebook with full analysis
- `fear_greed_index.csv`: Bitcoin sentiment data
- `historical_data.csv`: Hyperliquid trade history

## Summary of Results

- Sentiment coverage after alignment: ~87.2% of trading days matched to sentiment.
- Mean total PnL by sentiment (daily account+coin aggregates):
  - Fear: ~14,105
  - Greed: ~10,703
- Aggregate sentiment stats (mean values):
  - Extreme Greed: avg total PnL ~1,966, win rate ~0.533
  - Fear: avg total PnL ~14,105, win rate ~0.389
  - Greed: avg total PnL ~10,703, win rate ~0.388
  - Neutral: avg total PnL ~1,470, win rate ~0.182

## Results Snapshot

![Results Snapshot](results.png)

## How to Run

Open the notebook and run all cells in order:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Notes

- Trade timestamps are converted from epoch milliseconds and aligned to daily sentiment.
- Metrics are aggregated per day, account, and coin for sentiment comparisons.
