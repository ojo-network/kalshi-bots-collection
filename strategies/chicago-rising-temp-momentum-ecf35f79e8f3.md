# Chicago Rising-Temp Momentum

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/chicago-rising-temp-momentum-ecf35f79e8f3) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-34.62 |
| ROI on risk capital | -230.80% |
| Sharpe | -0.02 |
| Win rate | 20.00% |
| Max drawdown | $-35.48 |
| Trades | 40 |

Backtest window: `2026-03-26T16:23:00Z` to `2026-04-23T16:05:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "Chicago Rising-Temp Momentum"
strategy: custom
market:
  series_ticker: KXHIGHCHI
risk:
  max_position: 15
  price_floor: 0.20
  price_ceiling: 0.75
  max_loss: 12.0
loop:
  interval: 60
edge:
  chi:
    provider: nws
    station: KORD
    fields: [current_temp_f, temp_hour_3, temp_hour_6, forecast_high_f]
    refresh: 300s
rules:
  - name: rising_momentum
    when:
      all:
        - field: edge.chi.temp_hour_3
          op: ">"
          value_field: edge.chi.current_temp_f
        - field: edge.chi.temp_hour_6
          op: ">"
          value_field: edge.chi.temp_hour_3
        - field: price
          op: ">"
          value: 0.30
        - field: price
          op: "<"
          value: 0.70
    action: buy_yes
    size: 5
  - name: take_profit
    when:
      any:
        - field: price
          op: ">"
          value: 0.80
        - field: unrealized_pnl
          op: ">"
          value: 5.0
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -6.0
    action: sell_all
  - name: final_window
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "45m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/chicago-rising-temp-momentum-ecf35f79e8f3
