# NYC Pre-Close Drift

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/nyc-pre-close-drift-9cc8338b864e) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-21.31 |
| ROI on risk capital | -142.07% |
| Sharpe | -0.01 |
| Win rate | 42.11% |
| Max drawdown | $-27.17 |
| Trades | 75 |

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
strategy_name: "NYC Pre-Close Drift"
strategy: custom
market:
  series_ticker: KXHIGHNY
risk:
  max_position: 15
  price_floor: 0.20
  price_ceiling: 0.85
  max_loss: 12.0
loop:
  interval: 60
rules:
  - name: late_day_entry
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "10h"
        - field: price
          op: ">"
          value: 0.30
        - field: price
          op: "<"
          value: 0.75
    action: buy_yes
    size: 5
  - name: profit_exit
    when:
      any:
        - field: price
          op: ">"
          value: 0.80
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
  - name: blackout_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "45m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/nyc-pre-close-drift-9cc8338b864e
