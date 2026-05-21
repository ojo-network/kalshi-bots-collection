# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-e48d3c58d8df) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-480.24 |
| ROI on risk capital | -4802.40% |
| Sharpe | -0.04 |
| Win rate | 11.58% |
| Max drawdown | $-508.27 |
| Trades | 4596 |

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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-e48d3c58d8df
