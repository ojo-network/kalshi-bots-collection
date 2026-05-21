# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-b1333892b0e3) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-134.15 |
| ROI on risk capital | -2235.83% |
| Sharpe | -0.08 |
| Win rate | 11.64% |
| Max drawdown | $-135.73 |
| Trades | 1012 |

Backtest window: `2026-04-21T15:17:00Z` to `2026-05-21T15:15:00Z`.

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
  max_position: 6
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 5.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m, change_5m]
    refresh: 5s
rules:
  - name: reversion_buy_yes
    when:
      all:
        - field: price
          op: "<"
          value: 0.18
        - field: edge.btc.change_5m
          op: "<"
          value: -1.5
        - field: time_to_expiry
          op: ">"
          value: "10m"
    action: buy_yes
    size: 3

  - name: reversion_buy_no
    when:
      all:
        - field: price
          op: ">"
          value: 0.82
        - field: edge.btc.change_5m
          op: ">"
          value: 1.5
        - field: time_to_expiry
          op: ">"
          value: "10m"
    action: buy_no
    size: 3

  - name: momentum_buy_yes
    when:
      all:
        - field: price
          op: "<"
          value: 0.30
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.5
        - field: time_to_expiry
          op: ">"
          value: "9m"
    action: buy_yes
    size: 2

  - name: momentum_buy_no
    when:
      all:
        - field: price
          op: ">"
          value: 0.70
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.5
        - field: time_to_expiry
          op: ">"
          value: "9m"
    action: buy_no
    size: 2

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 5.0
    action: sell_all

  - name: exit_stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.0
    action: sell_all

  - name: exit_time
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1m"
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-b1333892b0e3
