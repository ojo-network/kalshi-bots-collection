# Mean Reversion on KXSOL15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxsol15m-4275c9a8b9da) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,580.75 |
| ROI on risk capital | -15807.50% |
| Sharpe | -0.03 |
| Win rate | 10.31% |
| Max drawdown | $-1,586.07 |
| Trades | 4828 |

Backtest window: `2026-04-12T10:56:00Z` to `2026-05-12T10:56:00Z`.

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
  series_ticker: "KXSOL15M"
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxsol15m-4275c9a8b9da
