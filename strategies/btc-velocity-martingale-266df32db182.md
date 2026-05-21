# BTC Velocity Martingale

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-velocity-martingale-266df32db182) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$16.39 |
| ROI on risk capital | 40.98% |
| Sharpe | 0.01 |
| Win rate | 64.29% |
| Max drawdown | $-2.25 |
| Trades | 28 |

Backtest window: `2026-04-16T18:15:00Z` to `2026-05-16T18:15:00Z`.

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
strategy_name: "BTC Velocity Martingale"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 40
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m, change_5m]
    refresh: 5s
rules:
  - name: buy_entry
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.05
        - field: edge.btc.velocity_1m
          op: "<"
          value: 0.167
        - field: edge.btc.change_5m
          op: ">"
          value: 0.002
        - field: price
          op: "<"
          value: 0.90
        - field: price
          op: ">"
          value: 0.05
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

  - name: buy_double_down
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.02
        - field: edge.btc.velocity_1m
          op: "<"
          value: 0.167
        - field: edge.btc.change_5m
          op: ">"
          value: -0.005
        - field: price
          op: "<"
          value: 0.40
        - field: price
          op: ">"
          value: 0.05
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 20
        - field: unrealized_pnl
          op: "<"
          value: -2.0
        - field: time_to_expiry
          op: ">"
          value: "6m"
    action: buy_yes
    size: 20

  - name: exit_pnl_target
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 5.0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: "<"
          value: -8.0
    action: sell_all

  - name: exit_on_velocity_collapse
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.05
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

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-velocity-martingale-266df32db182
