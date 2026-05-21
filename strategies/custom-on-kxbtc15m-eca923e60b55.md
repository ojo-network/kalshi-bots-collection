# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-eca923e60b55) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-272.64 |
| ROI on risk capital | -2726.40% |
| Sharpe | -0.07 |
| Win rate | 32.41% |
| Max drawdown | $-278.04 |
| Trades | 10304 |

Backtest window: `2026-03-27T20:14:00Z` to `2026-04-26T20:14:00Z`.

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
          value: 0.25
        - field: spread
          op: "<"
          value: 0.04
        - field: edge.btc.velocity_1m
          op: ">"
          value: -0.5
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: entry_no_reversion
    when:
      all:
        - field: price
          op: ">="
          value: 0.75
        - field: spread
          op: "<"
          value: 0.04
        - field: edge.btc.velocity_1m
          op: "<"
          value: 0.5
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 5

  - name: exit_profit
    when:
      any:
        - field: price
          op: "<="
          value: 0.45
        - field: price
          op: ">="
          value: 0.55
        - field: unrealized_pnl
          op: ">="
          value: 3.0
    action: sell_all

  - name: exit_time_decay
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "3m"
        - field: unrealized_pnl
          op: "<"
          value: 1.0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -5.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-eca923e60b55
