# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-5db9cb02d1f8) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-858.73 |
| ROI on risk capital | -9541.44% |
| Sharpe | 0.01 |
| Win rate | 34.32% |
| Max drawdown | $-933.14 |
| Trades | 6370 |

Backtest window: `2026-04-02T16:57:00Z` to `2026-05-02T16:57:00Z`.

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
  series_ticker: "KXBTC15M"
risk:
  max_position: 9
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 4.0
loop:
  interval: 10
params:
  entry_low: 0.35
  entry_high: 0.65
  exit_target: 0.50
  cooldown: 90
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-5db9cb02d1f8
