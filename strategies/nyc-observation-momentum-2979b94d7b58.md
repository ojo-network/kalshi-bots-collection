# NYC Observation Momentum

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/nyc-observation-momentum-2979b94d7b58) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-32.41 |
| ROI on risk capital | -162.05% |
| Sharpe | 0.00 |
| Win rate | 9.09% |
| Max drawdown | $-33.85 |
| Trades | 397 |

Backtest window: `2026-03-26T16:06:00Z` to `2026-04-23T16:06:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** observation_momentum
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "NYC Observation Momentum"
strategy: observation_momentum
market:
  series_ticker: KXHIGHNY
risk:
  max_position: 20
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 20.0
loop:
  interval: 60
params:
  lookback_periods: 6
  momentum_threshold: 0.05
  position_scale: 0.5

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/nyc-observation-momentum-2979b94d7b58
