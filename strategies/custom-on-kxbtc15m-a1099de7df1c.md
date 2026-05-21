# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-a1099de7df1c) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,213.59 |
| ROI on risk capital | -12135.90% |
| Sharpe | 0.02 |
| Win rate | 14.52% |
| Max drawdown | $-1,222.17 |
| Trades | 3380 |

Backtest window: `2026-04-21T15:05:00Z` to `2026-05-21T15:04:00Z`.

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
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 2.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 5s
rules:
  - name: buy_yes_strong
    when:
      all:
        - field: price
          op: "<"
          value: 0.35
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.5
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_yes
    size: 5

  - name: buy_no_strong
    when:
      all:
        - field: price
          op: ">"
          value: 0.65
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.5
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_no
    size: 5

  - name: buy_yes_moderate
    when:
      all:
        - field: price
          op: "<"
          value: 0.30
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.2
        - field: time_to_expiry
          op: ">"
          value: "8m"
    action: buy_yes
    size: 3

  - name: buy_no_moderate
    when:
      all:
        - field: price
          op: ">"
          value: 0.70
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.2
        - field: time_to_expiry
          op: ">"
          value: "8m"
    action: buy_no
    size: 3

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all

  - name: exit_stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -2.0
    action: sell_all

  - name: exit_time
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-a1099de7df1c
