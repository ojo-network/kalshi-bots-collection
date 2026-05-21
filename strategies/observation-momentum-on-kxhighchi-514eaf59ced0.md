# Observation Momentum on KXHIGHCHI

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/observation-momentum-on-kxhighchi-514eaf59ced0) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-9.96 |
| ROI on risk capital | -124.50% |
| Sharpe | -0.01 |
| Win rate | 7.41% |
| Max drawdown | $-14.71 |
| Trades | 275 |

Backtest window: `2026-03-26T19:28:00Z` to `2026-04-23T16:43:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** observation_momentum
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: observation_momentum
market:
  series_ticker: "KXHIGHCHI"
risk:
  max_position: 8
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 60
params:
  lookback_periods: 5
  momentum_threshold: 0.03
  position_scale: linear

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/observation-momentum-on-kxhighchi-514eaf59ced0
