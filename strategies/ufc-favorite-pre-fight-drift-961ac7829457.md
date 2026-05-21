# UFC Favorite Pre-Fight Drift

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/ufc-favorite-pre-fight-drift-961ac7829457) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1.22 |
| ROI on risk capital | -12.20% |
| Sharpe | 0.00 |
| Win rate | 66.67% |
| Max drawdown | $-5.12 |
| Trades | 8 |

Backtest window: `2026-03-28T17:36:00Z` to `2026-04-19T02:06:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "UFC Favorite Pre-Fight Drift"
strategy: custom
market:
  series_ticker: KXUFCMOV
risk:
  max_position: 10
  price_floor: 0.55
  price_ceiling: 0.90
  max_loss: 10.0
loop:
  interval: 60
rules:
  - name: favorite_entry
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3h"
        - field: price
          op: ">"
          value: 0.60
        - field: price
          op: "<"
          value: 0.80
    action: buy_yes
    size: 4
  - name: profit_exit
    when:
      any:
        - field: price
          op: ">"
          value: 0.92
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -4.0
    action: sell_all
  - name: late_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "20m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/ufc-favorite-pre-fight-drift-961ac7829457
