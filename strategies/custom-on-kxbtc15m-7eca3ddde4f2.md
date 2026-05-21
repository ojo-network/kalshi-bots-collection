# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-7eca3ddde4f2) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$12,291.36 |
| ROI on risk capital | 61456.80% |
| Sharpe | 0.04 |
| Win rate | 82.79% |
| Max drawdown | $-14.42 |
| Trades | 9574 |

Backtest window: `2026-04-11T19:45:00Z` to `2026-05-11T19:45:00Z`.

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
  price_floor: 0.01
  price_ceiling: 0.70
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 5s
rules:
  - name: buy_on_velocity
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
          value: 0.01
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
    size: 20

  - name: exit_profit_target
    when:
      all:
        - field: position_size
          op: "=="
          value: 20
        - field: unrealized_pnl
          op: ">"
          value: 5.0
        - field: price
          op: ">"
          value: 0.01
    action: buy_no
    size: 20

  - name: exit_price_spike
    when:
      all:
        - field: position_size
          op: "=="
          value: 20
        - field: price
          op: ">"
          value: 0.65
        - field: price
          op: ">"
          value: 0.01
    action: buy_no
    size: 20

  - name: stop_loss
    when:
      all:
        - field: position_size
          op: "=="
          value: 20
        - field: unrealized_pnl
          op: "<"
          value: -3.0
        - field: price
          op: ">"
          value: 0.01
    action: buy_no
    size: 20

  - name: exit_on_velocity_collapse
    when:
      all:
        - field: position_size
          op: "=="
          value: 20
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.05
        - field: price
          op: ">"
          value: 0.01
    action: buy_no
    size: 20

  - name: time_stop
    when:
      all:
        - field: position_size
          op: "=="
          value: 20
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: buy_no
    size: 20

  - name: emergency_flatten
    when:
      all:
        - field: position_size
          op: ">"
          value: 40
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-7eca3ddde4f2
