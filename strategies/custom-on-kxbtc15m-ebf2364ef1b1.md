# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-ebf2364ef1b1) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-2.19 |
| ROI on risk capital | -21.90% |
| Sharpe | 0.00 |
| Win rate | 56.52% |
| Max drawdown | $-20.94 |
| Trades | 69 |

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
  max_position: 10
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 8.0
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
    refresh: 60s

rules:
  - name: heat_spike_entry
    when:
      all:
        - field: edge.nyc.temp_delta_from_forecast_high_f
          op: ">"
          value: 3
        - field: price
          op: "<"
          value: 0.70
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 5

  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
        - field: price
          op: ">"
          value: 0.88
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-ebf2364ef1b1
