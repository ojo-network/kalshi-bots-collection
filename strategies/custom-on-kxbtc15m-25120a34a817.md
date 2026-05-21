# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-25120a34a817) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$1,042.25 |
| ROI on risk capital | 13028.12% |
| Sharpe | 0.02 |
| Win rate | 66.96% |
| Max drawdown | $-11.52 |
| Trades | 10027 |

Backtest window: `2026-04-14T20:19:00Z` to `2026-05-14T20:19:00Z`.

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
          value: 0.1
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
        - field: unrealized_pnl
          op: "<"
          value: 0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-25120a34a817
