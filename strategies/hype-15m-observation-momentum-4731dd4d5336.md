# HYPE 15m Observation Momentum

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/hype-15m-observation-momentum-4731dd4d5336) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-71.28 |
| ROI on risk capital | -594.00% |
| Sharpe | -0.12 |
| Win rate | 34.83% |
| Max drawdown | $-75.22 |
| Trades | 437 |

Backtest window: `2026-04-23T15:15:00Z` to `2026-04-24T15:15:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** observation_momentum
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "HYPE 15m Observation Momentum"
strategy: observation_momentum
market:
  series_ticker: KXHYPE15M
risk:
  max_position: 12
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 10.0
loop:
  interval: 30
params:
  lookback_periods: 3
  momentum_threshold: 0.08
  position_scale: 0.3

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/hype-15m-observation-momentum-4731dd4d5336
