# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-314d067dbdeb) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-27.59 |
| ROI on risk capital | -2759.00% |
| Sharpe | -0.03 |
| Win rate | 6.51% |
| Max drawdown | $-29.97 |
| Trades | 3012 |

Backtest window: `2026-04-10T16:45:00Z` to `2026-05-10T16:45:00Z`.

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
  max_position: 1
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 0.50
loop:
  interval: 10
params:
  entry_low: 0.08
  entry_high: 0.92
  exit_target: 0.50
  cooldown: 90
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-314d067dbdeb
