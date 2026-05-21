# BTC Scalp Loop

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-scalp-loop-a2c07079269c) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$1.19 |
| ROI on risk capital | 119.00% |
| Sharpe | 0.01 |
| Win rate | 100.00% |
| Max drawdown | $-0.20 |
| Trades | 18 |

Backtest window: `2026-04-08T13:52:00Z` to `2026-05-08T13:52:00Z`.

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
strategy_name: "BTC Scalp Loop"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 1
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 8.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields:
      - ema_12_1m
      - sma_20_1m
      - change_5m
      - velocity_1m
    refresh: 10s
rules:
  - name: long_entry
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: edge.btc.ema_12_1m
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: ">"
          value: 0.005
        - field: price
          op: ">"
          value: 0.65
        - field: price
          op: "<"
          value: 0.88
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 1

  - name: short_entry
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: "<"
          value: -0.005
        - field: price
          op: ">"
          value: 0.65
        - field: price
          op: "<"
          value: 0.88
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 1

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 1.0
    action: sell_all

  - name: momentum_dipping
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 0
        - field: edge.btc.velocity_1m
          op: "<"
          value: 0.0001
    action: sell_all

  - name: time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
        - field: unrealized_pnl
          op: "<"
          value: 0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-scalp-loop-a2c07079269c
