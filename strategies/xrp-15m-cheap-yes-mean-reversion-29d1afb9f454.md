# XRP 15m Cheap-YES Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/xrp-15m-cheap-yes-mean-reversion-29d1afb9f454) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-326.14 |
| ROI on risk capital | -2174.27% |
| Sharpe | -0.07 |
| Win rate | 19.78% |
| Max drawdown | $-326.14 |
| Trades | 1850 |

Backtest window: `2026-03-28T16:21:00Z` to `2026-04-25T16:21:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "XRP 15m Cheap-YES Mean Reversion"
strategy: mean_reversion
market:
  series_ticker: KXXRP15M
risk:
  max_position: 15
  price_floor: 0.05
  price_ceiling: 0.50
  max_loss: 12.0
loop:
  interval: 30
params:
  entry_low: 0.08
  entry_high: 0.22
  exit_target: 0.35
  cooldown: 120

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/xrp-15m-cheap-yes-mean-reversion-29d1afb9f454
