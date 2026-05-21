# Mean Reversion on KXBNB15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbnb15m-79b82d1bce42) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-3,465.76 |
| ROI on risk capital | -17328.80% |
| Sharpe | 0.00 |
| Win rate | 12.60% |
| Max drawdown | $-3,467.83 |
| Trades | 4872 |

Backtest window: `2026-03-28T17:16:00Z` to `2026-04-27T17:15:00Z`.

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
  series_ticker: "KXBNB15M"
risk:
  max_position: 20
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbnb15m-79b82d1bce42
