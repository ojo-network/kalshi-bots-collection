# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0105dba77bb6) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$120.48 |
| ROI on risk capital | 1204.80% |
| Sharpe | 0.03 |
| Win rate | 94.01% |
| Max drawdown | $-3.00 |
| Trades | 334 |

Backtest window: `2026-04-12T13:19:00Z` to `2026-05-12T13:19:00Z`.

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
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, change_15m, velocity_1m, ema_12_1m]
    refresh: 10s

rules:
  - name: buy_yes_reversal
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: spread
          op: "<="
          value: 0.02
        - field: volume
          op: ">"
          value: 1000
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: price
          op: ">="
          value: 0.25
        - field: price
          op: "<="
          value: 0.50
        - field: edge.btc.change_15m
          op: "<"
          value: -0.001
        - field: edge.btc.change_5m
          op: ">"
          value: 0
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0
        - field: edge.btc.price
          op: ">"
          value_field: edge.btc.ema_12_1m
    action: buy_yes
    size: 5

  - name: buy_no_fade
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: spread
          op: "<="
          value: 0.02
        - field: volume
          op: ">"
          value: 1000
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: price
          op: ">="
          value: 0.50
        - field: price
          op: "<="
          value: 0.75
        - field: edge.btc.change_15m
          op: ">"
          value: 0.001
        - field: edge.btc.change_5m
          op: "<"
          value: 0
        - field: edge.btc.velocity_1m
          op: "<"
          value: 0
        - field: edge.btc.price
          op: "<"
          value_field: edge.btc.ema_12_1m
    action: buy_no
    size: 5

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 0.50
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -5.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0105dba77bb6
