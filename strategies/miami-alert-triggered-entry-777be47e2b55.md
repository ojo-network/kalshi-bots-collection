# Miami Alert-Triggered Entry

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/miami-alert-triggered-entry-777be47e2b55) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-17.82 |
| ROI on risk capital | -118.80% |
| Sharpe | 0.01 |
| Win rate | 50.00% |
| Max drawdown | $-24.22 |
| Trades | 67 |

Backtest window: `2026-03-26T16:06:00Z` to `2026-04-23T16:06:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "Miami Alert-Triggered Entry"
strategy: custom
market:
  series_ticker: KXHIGHMIA
risk:
  max_position: 15
  price_floor: 0.15
  price_ceiling: 0.80
  max_loss: 12.0
loop:
  interval: 60
edge:
  mia:
    provider: nws
    station: KMIA
    fields: [alert_active, forecast_high_f, current_temp_f]
    refresh: 300s
rules:
  - name: alert_entry
    when:
      all:
        - field: edge.mia.alert_active
          op: "=="
          value: 1
        - field: price
          op: ">"
          value: 0.25
        - field: price
          op: "<"
          value: 0.65
    action: buy_yes
    size: 5
  - name: profit_exit
    when:
      any:
        - field: price
          op: ">"
          value: 0.75
        - field: unrealized_pnl
          op: ">"
          value: 4.0
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all
  - name: end_of_window
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/miami-alert-triggered-entry-777be47e2b55
