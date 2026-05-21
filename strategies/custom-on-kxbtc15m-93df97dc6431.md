# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-93df97dc6431) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$6,753.56 |
| ROI on risk capital | 67535.60% |
| Sharpe | 0.06 |
| Win rate | 80.77% |
| Max drawdown | $-9.21 |
| Trades | 14668 |

Backtest window: `2026-04-20T17:07:00Z` to `2026-05-20T17:06:00Z`.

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
    size: 10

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
    size: 10

  - name: exit_yes_profit_target
    when:
      all:
        - field: position_size
          op: "=="
          value: 10
        - field: unrealized_pnl
          op: ">"
          value: 5.0
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: exit_yes_price_spike
    when:
      all:
        - field: position_size
          op: "=="
          value: 10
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
          op: "=="
          value: 10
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
          op: "=="
          value: 10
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
          op: "=="
          value: 10
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.05
        - field: price
          op: ">"
          value: 0.10
    action: sell_all

  - name: time_stop
    when:
      all:
        - field: position_size
          op: "=="
          value: 10
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

  - name: post_exit_cooldown
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "28m"
    action: skip

  - name: emergency_flatten
    when:
      all:
        - field: position_size
          op: ">"
          value: 20
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-93df97dc6431
