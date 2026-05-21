# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-82d9cf6b15fc) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$655.36 |
| ROI on risk capital | 13107.20% |
| Sharpe | 0.02 |
| Win rate | 42.54% |
| Max drawdown | $-20.29 |
| Trades | 2092 |

Backtest window: `2026-04-19T22:49:00Z` to `2026-05-19T22:48:00Z`.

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
  max_position: 5
  price_floor: 0.15
  price_ceiling: 0.70
  max_loss: 100.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 10s

rules:
  - name: buy_yes_momentum
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.08
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "4m"
        - field: time_to_expiry
          op: "<"
          value: "8m"
        - field: position_size
          op: "=="
          value: 0
        - field: price
          op: ">"
          value: 0.15
        - field: price
          op: "<"
          value: 0.45
    action: buy_yes
    size: 5

  - name: buy_no_dump
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.08
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "4m"
        - field: time_to_expiry
          op: "<"
          value: "8m"
        - field: position_size
          op: "=="
          value: 0
        - field: price
          op: ">"
          value: 0.55
        - field: price
          op: "<"
          value: 0.85
    action: buy_no
    size: 5

  - name: cancel_unfilled
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
        - field: position_size
          op: "=="
          value: 0
    action: cancel_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-82d9cf6b15fc
