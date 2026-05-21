# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-af39dceb121a) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$5,012.93 |
| ROI on risk capital | 10025.86% |
| Sharpe | 0.04 |
| Win rate | 64.39% |
| Max drawdown | $-37.52 |
| Trades | 17974 |

Backtest window: `2026-04-18T19:10:00Z` to `2026-05-18T19:10:00Z`.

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
  max_position: 50
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 5.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 5s
rules:
  - name: buy_yes_on_velocity_up
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.167
        - field: price
          op: "<"
          value: 0.70
        - field: price
          op: ">"
          value: 0.10
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "3m"
    action: buy_yes
    size: 15

  - name: buy_no_on_velocity_down
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.167
        - field: price
          op: ">"
          value: 0.30
        - field: price
          op: "<"
          value: 0.90
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "3m"
    action: buy_no
    size: 15

  - name: buy_yes_value
    when:
      all:
        - field: price
          op: "<"
          value: 0.25
        - field: price
          op: ">"
          value: 0.10
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_yes
    size: 30

  - name: buy_no_value
    when:
      all:
        - field: price
          op: ">"
          value: 0.75
        - field: price
          op: "<"
          value: 0.90
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_no
    size: 30

  - name: exit_yes_profit_target
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 4.0
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: exit_yes_price_spike
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: price
          op: ">"
          value: 0.65
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: exit_no_price_drop
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: price
          op: "<"
          value: 0.35
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: "<"
          value: -3.0
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: exit_on_velocity_reversal
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.05
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: time_stop
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

  - name: emergency_flatten
    when:
      all:
        - field: position_size
          op: ">"
          value: 50
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-af39dceb121a
