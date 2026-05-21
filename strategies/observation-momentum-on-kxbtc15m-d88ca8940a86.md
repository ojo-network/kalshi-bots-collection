# Observation Momentum on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/observation-momentum-on-kxbtc15m-d88ca8940a86) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,551.00 |
| ROI on risk capital | -1551.00% |
| Sharpe | -0.02 |
| Win rate | 58.21% |
| Max drawdown | $-1,557.81 |
| Trades | 19340 |

Backtest window: `2026-03-28T23:59:00Z` to `2026-04-19T23:59:00Z`.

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
  series_ticker: KXBTC15M
risk:
  max_position: 100
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  lookback_periods: 3
  momentum_threshold: 0.01

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/observation-momentum-on-kxbtc15m-d88ca8940a86
