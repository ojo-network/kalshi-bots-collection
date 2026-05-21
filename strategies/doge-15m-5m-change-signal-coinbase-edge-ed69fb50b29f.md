# DOGE 15m 5m Change Signal (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/doge-15m-5m-change-signal-coinbase-edge-ed69fb50b29f) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$2.35 |
| ROI on risk capital | 19.58% |
| Sharpe | 0.02 |
| Win rate | 83.33% |
| Max drawdown | $-6.26 |
| Trades | 15 |

Backtest window: `2026-04-23T15:13:00Z` to `2026-04-24T15:13:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "DOGE 15m 5m Change Signal (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXDOGE15M
risk:
  max_position: 12
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 10.0
loop:
  interval: 30
edge:
  doge:
    provider: coinbase
    symbol: DOGE-USD
    fields: [change_5m, change_15m, price]
    refresh: 10s
rules:
  - name: momentum_long
    when:
      all:
        - field: edge.doge.change_5m
          op: ">"
          value: 0.002
        - field: edge.doge.change_15m
          op: ">"
          value: 0.004
        - field: price
          op: ">"
          value: 0.25
        - field: price
          op: "<"
          value: 0.75
    action: buy_yes
    size: 4
  - name: momentum_short
    when:
      all:
        - field: edge.doge.change_5m
          op: "<"
          value: -0.002
        - field: edge.doge.change_15m
          op: "<"
          value: -0.004
        - field: price
          op: ">"
          value: 0.30
        - field: price
          op: "<"
          value: 0.80
    action: buy_no
    size: 4
  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 2.5
        - field: price
          op: ">"
          value: 0.82
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.5
    action: sell_all
  - name: time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/doge-15m-5m-change-signal-coinbase-edge-ed69fb50b29f
