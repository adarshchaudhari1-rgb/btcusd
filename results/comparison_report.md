# BTCUSD Strategy Backtest Comparison

- Period: 2025-07-25 to 2026-12-07 (144042 x 5-min candles)
- Starting equity: $10,000 | Risk per trade: 1% of equity
- All strategies use identical trade management: 1:2 target, breakeven at 1R, trail-lock at 1.5R

| Strategy | Trades | Win Rate | Profit Factor | Total Return | Max Drawdown | Avg R |
|---|---|---|---|---|---|---|
| Current Strategy (close-vs-EMA IB/Marubozu + swing HH/LL) | 5105 | 39.5% | 1.18 | 4990.0% | 20.3% | 0.08 |
| EMA 9/21 Crossover (trend-following baseline) | 2091 | 33.7% | 0.88 | -68.5% | 74.3% | -0.05 |
| Donchian Channel Breakout (20-period) | 623 | 33.5% | 0.96 | -9.5% | 32.8% | -0.01 |

**Best total return over this period: Current Strategy (close-vs-EMA IB/Marubozu + swing HH/LL)** (4990.0%)

_Note: past performance on historical data doesn't guarantee future results. Check trade counts before trusting a metric — a strategy with very few trades can show a misleadingly extreme win rate or return._
