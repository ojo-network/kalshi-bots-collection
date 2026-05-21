# ETH 1h VWAP Trend (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/eth-1h-vwap-trend-coinbase-edge-afddc7da7094) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-3.70 |
| ROI on risk capital | -46.25% |
| Sharpe | 0.00 |
| Win rate | 40.00% |
| Max drawdown | $-4.17 |
| Trades | 13 |

Backtest window: `2026-04-01T11:35:00Z` to `2026-05-01T11:35:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "ETH 1h VWAP Trend (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXETH
risk:
  max_position: 8
  price_floor: 0.20
  price_ceiling: 0.65
  max_loss: 6.0
loop:
  interval: 60
edge:
  eth:
    provider: coinbase
    symbol: ETH-USD
    fields: [price, vwap_1h, change_5m, change_15m]
    refresh: 20s
rules:
  - name: trend_long
    when:
      all:
        - field: edge.eth.price
          op: ">"
          value_field: edge.eth.vwap_1h
        - field: edge.eth.change_5m
          op: ">"
          value: 0.005
        - field: edge.eth.change_15m
          op: ">"
          value: 0.008
        - field: price
          op: ">"
          value: 0.32
        - field: price
          op: "<"
          value: 0.55
    action: buy_yes
    size: 3
  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 1.5
        - field: price
          op: ">"
          value: 0.78
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -2.5
    action: sell_all
  - name: time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "10m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/eth-1h-vwap-trend-coinbase-edge-afddc7da7094
