# Observation Momentum on KXHIGHCHI-26APR23-B82.5

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/observation-momentum-on-kxhighchi-26apr23-b82-5-555732e7f751) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-27.03 |
| ROI on risk capital | -135.15% |
| Sharpe | -0.01 |
| Win rate | 3.85% |
| Max drawdown | $-38.09 |
| Trades | 526 |

Backtest window: `2026-03-27T03:59:00Z` to `2026-04-22T21:35:00Z`.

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
  ticker: "KXHIGHCHI-26APR23-B82.5"
risk:
  max_position: 20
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/observation-momentum-on-kxhighchi-26apr23-b82-5-555732e7f751
