# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-4d1f19480f35) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-29.89 |
| ROI on risk capital | -597.80% |
| Sharpe | -0.01 |
| Win rate | 13.68% |
| Max drawdown | $-42.36 |
| Trades | 1272 |

Backtest window: `2026-03-30T20:30:00Z` to `2026-04-29T20:30:00Z`.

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
  max_position: 5
  price_floor: 0.10
  price_ceiling: 0.40
loop:
  interval: 10
params:
  entry_low: 0.13
  entry_high: 0.36
  exit_target: 0.50
  cooldown: 15
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-4d1f19480f35
