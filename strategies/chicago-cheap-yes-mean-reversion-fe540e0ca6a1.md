# Chicago Cheap-YES Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/chicago-cheap-yes-mean-reversion-fe540e0ca6a1) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-12.31 |
| ROI on risk capital | -61.55% |
| Sharpe | -0.01 |
| Win rate | 17.24% |
| Max drawdown | $-15.95 |
| Trades | 58 |

Backtest window: `2026-03-26T16:23:00Z` to `2026-04-23T16:05:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "Chicago Cheap-YES Mean Reversion"
strategy: mean_reversion
market:
  series_ticker: KXHIGHCHI
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.40
  max_loss: 15.0
loop:
  interval: 60
params:
  entry_low: 0.08
  entry_high: 0.20
  exit_target: 0.35
  cooldown: 1800

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/chicago-cheap-yes-mean-reversion-fe540e0ca6a1
