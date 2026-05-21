# Custom on KXFED-26DEC-T2.75

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxfed-26dec-t2-75-a5fd6f053260) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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

Backtest window: `2026-04-28T13:36:00Z` to `2026-04-29T13:14:00Z`.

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
  ticker: "KXFED-26DEC-T2.75"
risk:
  max_position: 10
  price_floor: 0.70
  price_ceiling: 0.95
  max_loss: 400.00
loop:
  interval: 60
rules:
  - name: buy_yes_near_certainty
    when:
      all:
        - field: price
          op: ">="
          value: 0.80
        - field: price
          op: "<="
          value: 0.88
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 10

  - name: buy_no_dip
    when:
      all:
        - field: price
          op: "<="
          value: 0.20
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 10

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 5.00
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -40.00
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxfed-26dec-t2-75-a5fd6f053260
