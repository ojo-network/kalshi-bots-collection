# XRP 15m VWAP Trend (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/xrp-15m-vwap-trend-coinbase-edge-9356597a1801) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-24.25 |
| ROI on risk capital | -202.08% |
| Sharpe | -0.01 |
| Win rate | 58.14% |
| Max drawdown | $-29.30 |
| Trades | 126 |

Backtest window: `2026-04-23T15:15:00Z` to `2026-04-24T15:15:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "XRP 15m VWAP Trend (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXXRP15M
risk:
  max_position: 12
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 10.0
loop:
  interval: 30
edge:
  xrp:
    provider: coinbase
    symbol: XRP-USD
    fields: [price, vwap_1h, change_15m]
    refresh: 10s
rules:
  - name: above_vwap_long
    when:
      all:
        - field: edge.xrp.price
          op: ">"
          value_field: edge.xrp.vwap_1h
        - field: edge.xrp.change_15m
          op: ">"
          value: 0.002
        - field: price
          op: ">"
          value: 0.25
        - field: price
          op: "<"
          value: 0.70
    action: buy_yes
    size: 4
  - name: below_vwap_short
    when:
      all:
        - field: edge.xrp.price
          op: "<"
          value_field: edge.xrp.vwap_1h
        - field: edge.xrp.change_15m
          op: "<"
          value: -0.002
        - field: price
          op: ">"
          value: 0.30
        - field: price
          op: "<"
          value: 0.75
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/xrp-15m-vwap-trend-coinbase-edge-9356597a1801
