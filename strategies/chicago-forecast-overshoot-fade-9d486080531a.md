# Chicago Forecast-Overshoot Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/chicago-forecast-overshoot-fade-9d486080531a) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$1.48 |
| ROI on risk capital | 9.87% |
| Sharpe | 0.00 |
| Win rate | 66.67% |
| Max drawdown | $-10.29 |
| Trades | 12 |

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
strategy_name: "Chicago Forecast-Overshoot Fade"
strategy: custom
market:
  series_ticker: KXHIGHCHI
risk:
  max_position: 15
  price_floor: 0.05
  price_ceiling: 0.60
  max_loss: 12.0
loop:
  interval: 60
edge:
  chi:
    provider: nws
    station: KORD
    fields: [current_temp_f, forecast_high_f, temp_delta_from_forecast_high_f]
    refresh: 300s
rules:
  - name: overshoot_entry
    when:
      all:
        - field: edge.chi.temp_delta_from_forecast_high_f
          op: ">"
          value: -1.0
        - field: price
          op: ">"
          value: 0.15
        - field: price
          op: "<"
          value: 0.45
    action: buy_yes
    size: 5
  - name: take_profit
    when:
      any:
        - field: price
          op: ">"
          value: 0.65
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
  - name: time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "20m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/chicago-forecast-overshoot-fade-9d486080531a
