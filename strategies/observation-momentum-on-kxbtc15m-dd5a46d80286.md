# Observation Momentum on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/observation-momentum-on-kxbtc15m-dd5a46d80286) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-735.24 |
| ROI on risk capital | -367.62% |
| Sharpe | -0.01 |
| Win rate | 66.21% |
| Max drawdown | $-741.57 |
| Trades | 15552 |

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
  max_position: 200
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  lookback_periods: 5
  momentum_threshold: 0.01

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/observation-momentum-on-kxbtc15m-dd5a46d80286
