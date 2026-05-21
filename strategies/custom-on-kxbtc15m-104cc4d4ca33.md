# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-104cc4d4ca33) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-102.31 |
| ROI on risk capital | -25.58% |
| Sharpe | -0.01 |
| Win rate | 0.00% |
| Max drawdown | $-102.31 |
| Trades | 20 |

Backtest window: `2026-04-13T16:15:00Z` to `2026-05-13T16:15:00Z`.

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
  max_position: 400
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 300.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 10s
rules:
  - name: profit_take
    when:
      all:
        - field: price
          op: "<="
          value: 0.20
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: late_stop_loss
    when:
      all:
        - field: price
          op: ">="
          value: 0.85
        - field: time_to_expiry
          op: "<="
          value: "4m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: entry_no
    when:
      all:
        - field: price
          op: ">="
          value: 0.58
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">="
          value: "7m"
        - field: edge.btc.velocity_1m
          op: ">"
          value: 5
    action: buy_no
    size: 50

  - name: entry_yes
    when:
      all:
        - field: price
          op: "<="
          value: 0.42
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">="
          value: "7m"
        - field: edge.btc.velocity_1m
          op: "<"
          value: -5
    action: buy_yes
    size: 50

  - name: win_reset
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 0
        - field: time_to_expiry
          op: "<="
          value: "30s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: global_stop
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -300.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-104cc4d4ca33
