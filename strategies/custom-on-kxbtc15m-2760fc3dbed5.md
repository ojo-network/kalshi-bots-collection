# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2760fc3dbed5) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$61.74 |
| ROI on risk capital | 617.40% |
| Sharpe | 0.02 |
| Win rate | 81.73% |
| Max drawdown | $-5.61 |
| Trades | 416 |

Backtest window: `2026-04-01T18:22:00Z` to `2026-05-01T18:22:00Z`.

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
  series_ticker: KXBTC15M
risk:
  max_position: 10
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 8.0
loop:
  interval: 15
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, sma_20_1m, sma_50_5m]
    refresh: 10s
rules:
  - name: long_momentum
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: 0.003
        - field: edge.btc.price
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: price
          op: "<"
          value: 0.85
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 3

  - name: short_momentum
    when:
      all:
        - field: edge.btc.change_5m
          op: "<"
          value: -0.003
        - field: edge.btc.price
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: price
          op: ">"
          value: 0.15
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 3

  - name: exit_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 2.0
    action: sell_all

  - name: exit_momentum_lost
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: "<"
          value: -0.003
    action: sell_all

  - name: exit_momentum_lost_short
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: ">"
          value: 0.003
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all

  - name: exit_near_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2760fc3dbed5
