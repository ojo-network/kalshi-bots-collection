# NYC Temp Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/nyc-temp-fade-d3077be03151) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $0.00 |
| ROI on risk capital | 0.00% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $0.00 |
| Trades | 0 |

Backtest window: `` to ``.

## Strategy Spec

- **Platform:** polymarket_us
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: polymarket_us
strategy: custom
strategy_name: "NYC Temp Fade"
market:
  slug: "tc-temp-nychigh-2026-05-20-lt89f"
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 60
edge:
  weather:
    provider: nws
    station: KLGA
    fields: [current_temp_f, forecast_high_f]
    refresh: 5m
rules:
  - name: exit_position
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
    action: sell_all
  - name: forecast_out_of_range
    when:
      any:
        - field: edge.weather.forecast_high_f
          op: "<"
          value: 56
        - field: edge.weather.current_temp_f
          op: ">"
          value: 59
    action: buy_no
    size: 1
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/nyc-temp-fade-d3077be03151
