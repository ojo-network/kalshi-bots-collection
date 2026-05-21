# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-bfe77011f2f3) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$369.03 |
| ROI on risk capital | 6150.50% |
| Sharpe | 0.04 |
| Win rate | 61.46% |
| Max drawdown | $-2.74 |
| Trades | 3745 |

Backtest window: `2026-03-27T22:11:00Z` to `2026-04-26T22:11:00Z`.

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
  price_floor: 0.15
  price_ceiling: 0.85
loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, velocity_1m]
    refresh: 5s

rules:
  - name: entry_yes_reversion
    when:
      all:
        - field: price
          op: "<="
          value: 0.22
        - field: spread
          op: "<"
          value: 0.02
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.0
        - field: position_size
          op: "<="
          value: 3
    action: buy_yes
    size: 3

  - name: entry_no_reversion
    when:
      all:
        - field: price
          op: ">="
          value: 0.78
        - field: spread
          op: "<"
          value: 0.02
        - field: edge.btc.velocity_1m
          op: "<"
          value: 0.0
        - field: position_size
          op: "<="
          value: 3
    action: buy_no
    size: 3

  - name: exit_profit
    when:
      any:
        - field: price
          op: "<="
          value: 0.42
        - field: price
          op: ">="
          value: 0.58
        - field: unrealized_pnl
          op: ">="
          value: 2.0
    action: sell_all

  - name: exit_time_decay
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "2m"
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -3.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-bfe77011f2f3
