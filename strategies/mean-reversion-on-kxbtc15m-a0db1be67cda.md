# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-a0db1be67cda) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-481.32 |
| ROI on risk capital | -2406.60% |
| Sharpe | 0.02 |
| Win rate | 11.61% |
| Max drawdown | $-508.27 |
| Trades | 4600 |

Backtest window: `2026-03-27T16:40:00Z` to `2026-04-24T16:40:00Z`.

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
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 15.0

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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-a0db1be67cda
