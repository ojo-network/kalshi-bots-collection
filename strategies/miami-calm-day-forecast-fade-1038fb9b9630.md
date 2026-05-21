# Miami Calm-Day Forecast Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/miami-calm-day-forecast-fade-1038fb9b9630) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-7.82 |
| ROI on risk capital | -52.13% |
| Sharpe | -0.01 |
| Win rate | 28.57% |
| Max drawdown | $-9.46 |
| Trades | 26 |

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
strategy_name: "Miami Calm-Day Forecast Fade"
strategy: custom
market:
  series_ticker: KXHIGHMIA
risk:
  max_position: 15
  price_floor: 0.05
  price_ceiling: 0.45
  max_loss: 10.0
loop:
  interval: 60
edge:
  mia:
    provider: nws
    station: KMIA
    fields: [forecast_high_f, precip_prob, alert_active]
    refresh: 300s
rules:
  - name: fade_cheap_calm_day
    when:
      all:
        - field: price
          op: ">"
          value: 0.10
        - field: price
          op: "<"
          value: 0.25
        - field: edge.mia.alert_active
          op: "=="
          value: 0
        - field: edge.mia.precip_prob
          op: "<"
          value: 0.5
    action: buy_yes
    size: 5
  - name: exit_profit
    when:
      any:
        - field: price
          op: ">"
          value: 0.35
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all
  - name: late_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/miami-calm-day-forecast-fade-1038fb9b9630
