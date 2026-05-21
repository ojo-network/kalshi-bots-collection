# Custom on KXHIGHMIA-26APR23-B81.5

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxhighmia-26apr23-b81-5-e1b8ed0ab21b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-50.03 |
| ROI on risk capital | -250.15% |
| Sharpe | 0.00 |
| Win rate | 36.36% |
| Max drawdown | $-54.29 |
| Trades | 61 |

Backtest window: `2026-03-26T16:54:00Z` to `2026-04-22T16:54:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: custom

market:
  ticker: "KXHIGHMIA-26APR23-B81.5"

risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 8.0

loop:
  interval: 60

edge:
  mia:
    provider: nws
    station: KMIA
    fields:
      - current_temp_f
      - forecast_high_f
      - temp_delta_from_forecast_high_f
      - observation_age_sec
    refresh: 60s

rules:
  - name: fade_extreme_heat_strong
    when:
      all:
        - field: edge.mia.observation_age_sec
          op: "<"
          value: 600
        - field: edge.mia.current_temp_f
          op: "<"
          value: 79
        - field: edge.mia.forecast_high_f
          op: "<"
          value: 82
        - field: price
          op: ">"
          value: 0.20
        - field: time_to_expiry
          op: ">"
          value: "1h"
        - field: position_size
          op: "<"
          value: 20
    action: buy_no
    size: 5

  - name: fade_extreme_heat_moderate
    when:
      all:
        - field: edge.mia.observation_age_sec
          op: "<"
          value: 600
        - field: edge.mia.current_temp_f
          op: "<"
          value: 81
        - field: edge.mia.forecast_high_f
          op: "<"
          value: 82
        - field: price
          op: ">"
          value: 0.15
        - field: time_to_expiry
          op: ">"
          value: "2h"
        - field: position_size
          op: "<"
          value: 10
    action: buy_no
    size: 3

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 5.0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -8.0
    action: sell_all

  - name: close_before_expiry
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxhighmia-26apr23-b81-5-e1b8ed0ab21b
