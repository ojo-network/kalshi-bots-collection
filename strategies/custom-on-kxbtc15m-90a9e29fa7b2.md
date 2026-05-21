# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-90a9e29fa7b2) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$959.51 |
| ROI on risk capital | 11993.88% |
| Sharpe | 0.03 |
| Win rate | 68.73% |
| Max drawdown | $-10.15 |
| Trades | 9265 |

Backtest window: `2026-04-14T14:45:00Z` to `2026-05-14T14:45:00Z`.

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
  max_position: 8
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 10s

rules:
  - name: buy_on_velocity
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.2
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "<"
          value: 8
        - field: price
          op: ">"
          value: 0.10
        - field: price
          op: "<"
          value: 0.65
    action: buy_yes
    size: 2

  - name: reentry_pullback
    when:
      all:
        - field: price
          op: "<"
          value: 0.45
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.05
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "<"
          value: 8
    action: buy_yes
    size: 2

  - name: scale_out_half
    when:
      all:
        - field: price
          op: ">"
          value: 0.55
        - field: position_size
          op: ">="
          value: 4
    action: sell_all

  - name: exit_profit_price
    when:
      all:
        - field: price
          op: ">"
          value: 0.70
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_profit_pnl
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 5.0
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_time_decay
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "5m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_expiry
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -8.0
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-90a9e29fa7b2
