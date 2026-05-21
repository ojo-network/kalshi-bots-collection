# Observation Momentum on KXHIGHNY

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/observation-momentum-on-kxhighny-d7d084b9d2f0) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot rides established intraday trends once the move crosses a threshold, exiting at a small profit or at close.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-13.30 |
| ROI on risk capital | -166.25% |
| Sharpe | 0.00 |
| Win rate | 4.00% |
| Max drawdown | $-14.33 |
| Trades | 264 |

Backtest window: `2026-03-27T01:01:00Z` to `2026-04-23T01:01:00Z`.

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
  series_ticker: "KXHIGHNY"

risk:
  max_position: 8
  price_floor: 0.05
  price_ceiling: 0.95

loop:
  interval: 60

edge:
  nyc:
    provider: nws
    station: KLGA
    fields:
      - current_temp_f
      - forecast_high_f
      - temp_delta_from_forecast_high_f
      - temp_hour_1
      - temp_hour_3
      - temp_hour_6
      - precip_prob
      - alert_active
    refresh: 60s

params:
  lookback_periods: 5
  momentum_threshold: 0.03
  position_scale: linear

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/observation-momentum-on-kxhighny-d7d084b9d2f0
