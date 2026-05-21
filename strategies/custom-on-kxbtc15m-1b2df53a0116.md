# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-1b2df53a0116) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,392.07 |
| ROI on risk capital | -13920.70% |
| Sharpe | -0.14 |
| Win rate | 12.87% |
| Max drawdown | $-1,400.70 |
| Trades | 4194 |

Backtest window: `2026-04-21T15:13:00Z` to `2026-05-21T15:06:00Z`.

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
  max_loss: 3.0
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
          value: 0.22
        - field: edge.btc.change_5m
          op: "<"
          value: -1.0
        - field: time_to_expiry
          op: ">"
          value: "6m"
    action: buy_yes
    size: 5

  - name: reversion_buy_no
    when:
      all:
        - field: price
          op: ">"
          value: 0.78
        - field: edge.btc.change_5m
          op: ">"
          value: 1.0
        - field: time_to_expiry
          op: ">"
          value: "6m"
    action: buy_no
    size: 5

  - name: momentum_buy_yes
    when:
      all:
        - field: price
          op: "<"
          value: 0.35
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.3
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_yes
    size: 4

  - name: momentum_buy_no
    when:
      all:
        - field: price
          op: ">"
          value: 0.65
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.3
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_no
    size: 4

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

  - name: exit_reversal
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -1.0
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.3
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-1b2df53a0116
