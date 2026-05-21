# UFC Longshot Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/ufc-longshot-mean-reversion-6118ca7fb338) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-15.47 |
| ROI on risk capital | -103.13% |
| Sharpe | -0.04 |
| Win rate | 0.00% |
| Max drawdown | $-18.70 |
| Trades | 38 |

Backtest window: `2026-03-28T17:36:00Z` to `2026-04-19T02:05:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "UFC Longshot Mean Reversion"
strategy: mean_reversion
market:
  series_ticker: KXUFCMOV
risk:
  max_position: 15
  price_floor: 0.03
  price_ceiling: 0.40
  max_loss: 12.0
loop:
  interval: 60
params:
  entry_low: 0.05
  entry_high: 0.18
  exit_target: 0.30
  cooldown: 1800

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/ufc-longshot-mean-reversion-6118ca7fb338
