# Tennis Fav Dip

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/tennis-fav-dip-7e324e0171e2) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-35.59 |
| ROI on risk capital | -711.80% |
| Sharpe | 0.00 |
| Win rate | 39.85% |
| Max drawdown | $-37.77 |
| Trades | 266 |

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
strategy_name: "Tennis Fav Dip"
market:
  series_ticker: "KXATPMATCH"
risk:
  max_position: 5
  price_floor: 0.45
  price_ceiling: 0.85
  max_loss: 12.0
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
          value: 1.5
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/tennis-fav-dip-7e324e0171e2
