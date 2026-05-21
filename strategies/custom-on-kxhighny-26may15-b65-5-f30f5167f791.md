# Custom on KXHIGHNY-26MAY15-B65.5

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxhighny-26may15-b65-5-f30f5167f791) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-0.42 |
| ROI on risk capital | -5.25% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $-1.20 |
| Trades | 3 |

Backtest window: `2026-04-15T18:02:00Z` to `2026-05-15T17:57:00Z`.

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
  ticker: "KXHIGHNY-26MAY15-B65.5"
risk:
  max_position: 8
  price_floor: 0.05
  price_ceiling: 0.85
  max_loss: 10.0
loop:
  interval: 60

edge:
  nyc:
    provider: nws
    station: KLGA
    fields:
      - current_temp_f
      - temp_hour_3
      - temp_delta_from_forecast_high_f
    refresh: 60s

rules:
  - name: entry_temp_momentum
    when:
      all:
        - field: edge.nyc.temp_hour_3
          op: ">"
          value_field: edge.nyc.current_temp_f
        - field: edge.nyc.temp_delta_from_forecast_high_f
          op: ">"
          value: -3
        - field: edge.nyc.temp_hour_3
          op: ">="
          value: 63
        - field: edge.nyc.temp_hour_3
          op: "<="
          value: 66
        - field: price
          op: "<"
          value: 0.60
    action: buy_yes
    size: 4

  - name: exit_momentum_reversal
    when:
      all:
        - field: edge.nyc.current_temp_f
          op: ">"
          value_field: edge.nyc.temp_hour_3
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_window_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -10.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxhighny-26may15-b65-5-f30f5167f791
