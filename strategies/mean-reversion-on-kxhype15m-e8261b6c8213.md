# Mean Reversion on KXHYPE15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxhype15m-e8261b6c8213) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,752.26 |
| ROI on risk capital | -17522.60% |
| Sharpe | 0.06 |
| Win rate | 15.90% |
| Max drawdown | $-1,753.01 |
| Trades | 4982 |

Backtest window: `2026-03-29T15:13:00Z` to `2026-04-27T15:13:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: mean_reversion
market:
  series_ticker: "KXHYPE15M"
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
params:
  entry_low: 0.15
  entry_high: 0.85
  exit_target: 0.50
  cooldown: 60

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxhype15m-e8261b6c8213
