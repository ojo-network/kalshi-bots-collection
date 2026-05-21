# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-775f45f20e78) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-151.99 |
| ROI on risk capital | -759.95% |
| Sharpe | 0.01 |
| Win rate | 57.35% |
| Max drawdown | $-199.89 |
| Trades | 792 |

Backtest window: `2026-03-30T16:30:00Z` to `2026-04-29T16:30:00Z`.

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
  series_ticker: "KXBTC15M"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 60

edge:
  nyc:
    provider: nws
    station: KLGA
    fields:
      - temp_delta_from_forecast_high_f
      - current_temp_f
      - humidity
      - dew_point_f
      - wind_speed_mph
    refresh: 60s

rules:
  - name: heat_spike_entry
    when:
      all:
        - field: edge.nyc.temp_delta_from_forecast_high_f
          op: ">="
          value: 1
        - field: price
          op: "<"
          value: 0.75
        - field: spread
          op: "<"
          value: 0.05
    action: buy_yes
    size: 8

  - name: humidity_drop_entry
    when:
      all:
        - field: edge.nyc.humidity
          op: "<"
          value: 0.40
        - field: edge.nyc.wind_speed_mph
          op: ">"
          value: 10
        - field: price
          op: "<"
          value: 0.75
        - field: spread
          op: "<"
          value: 0.05
    action: buy_yes
    size: 8

  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 4.0
        - field: price
          op: ">"
          value: 0.90
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -6.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-775f45f20e78
