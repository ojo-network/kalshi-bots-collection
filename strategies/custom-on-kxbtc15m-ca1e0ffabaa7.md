# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-ca1e0ffabaa7) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-286.91 |
| ROI on risk capital | -1434.55% |
| Sharpe | -0.02 |
| Win rate | 22.36% |
| Max drawdown | $-288.24 |
| Trades | 7794 |

Backtest window: `2026-03-27T16:31:00Z` to `2026-04-22T16:30:00Z`.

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
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 25.0

loop:
  interval: 10

rules:
  - name: revenge_buy_yes
    when:
      all:
        - field: price
          op: "<"
          value: 0.20
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 3

  - name: revenge_buy_no
    when:
      all:
        - field: price
          op: ">"
          value: 0.80
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 3

  - name: revenge_double_yes
    when:
      all:
        - field: price
          op: "<"
          value: 0.20
        - field: unrealized_pnl
          op: "<"
          value: -3.0
        - field: position_size
          op: "<"
          value: 20
    action: buy_yes
    size: 6

  - name: revenge_double_no
    when:
      all:
        - field: price
          op: ">"
          value: 0.80
        - field: unrealized_pnl
          op: "<"
          value: -3.0
        - field: position_size
          op: "<"
          value: 20
    action: buy_no
    size: 6

  - name: take_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 5.0
        - field: price
          op: ">"
          value: 0.60
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -25.0
    action: sell_all

  - name: expiry_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-ca1e0ffabaa7
