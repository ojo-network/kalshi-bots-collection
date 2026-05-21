# DOGE 15m Observation Momentum

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/doge-15m-observation-momentum-f0fea9a64d78) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-652.41 |
| ROI on risk capital | -4349.40% |
| Sharpe | -0.06 |
| Win rate | 55.56% |
| Max drawdown | $-679.61 |
| Trades | 11904 |

Backtest window: `2026-03-28T17:30:00Z` to `2026-04-25T17:29:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** observation_momentum
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "DOGE 15m Observation Momentum"
strategy: observation_momentum
market:
  series_ticker: KXDOGE15M
risk:
  max_position: 15
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 12.0
loop:
  interval: 30
params:
  lookback_periods: 4
  momentum_threshold: 0.06
  position_scale: 0.4

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/doge-15m-observation-momentum-f0fea9a64d78
