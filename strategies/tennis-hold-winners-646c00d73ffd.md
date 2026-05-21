# Tennis Hold Winners

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/tennis-hold-winners-646c00d73ffd) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-41.90 |
| ROI on risk capital | -209.50% |
| Sharpe | 0.00 |
| Win rate | 43.70% |
| Max drawdown | $-44.31 |
| Trades | 270 |

Backtest window: `2026-04-08T14:09:00Z` to `2026-05-08T14:09:00Z`.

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
strategy_name: "Tennis Hold Winners"
market:
  series_ticker: "KXATPMATCH"
risk:
  max_position: 20
  price_floor: 0.50
  price_ceiling: 0.85
  max_loss: 15.0
loop:
  interval: 30
rules:
  - name: favorite_entry
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: price
          op: ">"
          value: 0.55
        - field: price
          op: "<"
          value: 0.80
        - field: spread
          op: "<"
          value: 0.04
        - field: volume
          op: ">"
          value: 500
        - field: time_to_expiry
          op: ">"
          value: "3h"
    action: buy_yes
    size: 5

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 1.00
    action: sell_all

  - name: cut_loser
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -1.5
    action: sell_all

  - name: expire_near_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1h"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/tennis-hold-winners-646c00d73ffd
