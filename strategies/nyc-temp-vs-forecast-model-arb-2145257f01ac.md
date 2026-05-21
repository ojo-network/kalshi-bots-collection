# NYC Temp-vs-Forecast Model Arb

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/nyc-temp-vs-forecast-model-arb-2145257f01ac) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-6.38 |
| ROI on risk capital | -31.90% |
| Sharpe | 0.00 |
| Win rate | 47.83% |
| Max drawdown | $-22.98 |
| Trades | 117 |

Backtest window: `2026-03-26T19:07:00Z` to `2026-04-23T19:07:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "NYC Temp-vs-Forecast Model Arb"
strategy: custom
market:
  series_ticker: KXHIGHNY
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.75
  max_loss: 15.0
loop:
  interval: 60
edge:
  nyc:
    provider: nws
    station: KLGA
    fields: [current_temp_f, forecast_high_f, temp_delta_from_forecast_high_f, temp_hour_3]
    refresh: 300s
rules:
  - name: model_divergence_long
    when:
      all:
        - field: edge.nyc.temp_delta_from_forecast_high_f
          op: ">"
          value: -2.0
        - field: price
          op: ">"
          value: 0.15
        - field: price
          op: "<"
          value: 0.50
    action: buy_yes
    size: 4
  - name: model_profit_exit
    when:
      any:
        - field: price
          op: ">"
          value: 0.60
        - field: unrealized_pnl
          op: ">"
          value: 6.0
    action: sell_all
  - name: model_stop
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all
  - name: model_time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "15m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/nyc-temp-vs-forecast-model-arb-2145257f01ac
