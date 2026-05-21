# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-5a1af046c293) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$339.31 |
| ROI on risk capital | 11310.33% |
| Sharpe | 0.03 |
| Win rate | 89.07% |
| Max drawdown | $-2.12 |
| Trades | 988 |

Backtest window: `2026-03-28T15:58:00Z` to `2026-04-27T15:58:00Z`.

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
  max_position: 3
  price_floor: 0.30
  price_ceiling: 0.70
loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, velocity_1m, ema_12_1m, sma_20_1m]
    refresh: 5s

rules:
  - name: entry_yes_momentum
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.velocity_1m
          op: ">"
          value: 1.0
        - field: price
          op: "<="
          value: 0.60
        - field: spread
          op: "<"
          value: 0.02
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 3

  - name: entry_no_momentum
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.velocity_1m
          op: "<"
          value: -1.0
        - field: price
          op: ">="
          value: 0.40
        - field: spread
          op: "<"
          value: 0.02
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 3

  - name: exit_take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 1.5
    action: sell_all

  - name: exit_momentum_died
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.5
        - field: unrealized_pnl
          op: "<"
          value: 0.5
    action: sell_all

  - name: exit_no_momentum_died
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.5
        - field: unrealized_pnl
          op: "<"
          value: 0.5
    action: sell_all

  - name: exit_time_decay
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "4m"
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -1.5
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-5a1af046c293
