# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-5e1cd7265813) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $0.00 |
| ROI on risk capital | 0.00% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $0.00 |
| Trades | 0 |

Backtest window: `2026-04-16T00:36:00Z` to `2026-05-16T00:36:00Z`.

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
  max_position: 15
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 8.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, velocity_1m, vwap_1h]
    refresh: 10s
rules:
  - name: vol_breakout_yes
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: 0.30
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.02
        - field: edge.btc.price
          op: ">"
          value_field: edge.btc.vwap_1h
        - field: price
          op: "<"
          value: 0.75
        - field: spread
          op: "<"
          value: 0.03
    action: buy_yes
    size: 5

  - name: vol_breakout_no
    when:
      all:
        - field: edge.btc.change_5m
          op: "<"
          value: -0.30
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.02
        - field: edge.btc.price
          op: "<"
          value_field: edge.btc.vwap_1h
        - field: price
          op: ">"
          value: 0.25
        - field: spread
          op: "<"
          value: 0.03
    action: buy_no
    size: 5

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 2.50
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all

  - name: time_flush
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "90s"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-5e1cd7265813
