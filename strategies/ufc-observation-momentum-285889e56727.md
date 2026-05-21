# UFC Observation Momentum

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/ufc-observation-momentum-285889e56727) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$2.11 |
| ROI on risk capital | 21.10% |
| Sharpe | 0.01 |
| Win rate | 18.18% |
| Max drawdown | $-10.07 |
| Trades | 36 |

Backtest window: `2026-03-28T17:36:00Z` to `2026-04-19T02:06:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** observation_momentum
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "UFC Observation Momentum"
strategy: observation_momentum
market:
  series_ticker: KXUFCMOV
risk:
  max_position: 10
  price_floor: 0.20
  price_ceiling: 0.80
  max_loss: 10.0
loop:
  interval: 60
params:
  lookback_periods: 8
  momentum_threshold: 0.10
  position_scale: 0.3

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/ufc-observation-momentum-285889e56727
