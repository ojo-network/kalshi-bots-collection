# BTC Sniper 40

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-sniper-40-49e65aba3566) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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

Backtest window: `2026-04-17T12:24:00Z` to `2026-05-17T12:24:00Z`.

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
strategy_name: "BTC Sniper 40"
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
  - name: buy_yes_entry
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.10
        - field: edge.btc.change_5m
          op: ">"
          value: 0.005
        - field: price
          op: ">"
          value: 0.15
        - field: price
          op: "<"
          value: 0.50
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "6m"
    action: buy_yes
    size: 40

  - name: buy_no_entry
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.10
        - field: edge.btc.change_5m
          op: "<"
          value: -0.005
        - field: price
          op: ">"
          value: 0.50
        - field: price
          op: "<"
          value: 0.85
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "6m"
    action: buy_no
    size: 40

  - name: exit_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 10.0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: "<"
          value: -4.0
        - field: time_to_expiry
          op: "<"
          value: "3m"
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-sniper-40-49e65aba3566
