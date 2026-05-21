# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-6a325092a376) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-809.54 |
| ROI on risk capital | -2023.85% |
| Sharpe | -0.05 |
| Win rate | 20.99% |
| Max drawdown | $-845.85 |
| Trades | 5460 |

Backtest window: `2026-03-27T17:14:00Z` to `2026-04-24T17:14:00Z`.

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
  max_position: 40
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 20.0
loop:
  interval: 10
params:
  entry_low: 0.25
  entry_high: 0.75
  exit_target: 0.50
  cooldown: 60

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-6a325092a376
