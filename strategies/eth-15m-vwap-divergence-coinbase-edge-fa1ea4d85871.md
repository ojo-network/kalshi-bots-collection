# ETH 15m VWAP Divergence (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/eth-15m-vwap-divergence-coinbase-edge-fa1ea4d85871) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$17.84 |
| ROI on risk capital | 148.67% |
| Sharpe | 0.00 |
| Win rate | 62.90% |
| Max drawdown | $-27.71 |
| Trades | 600 |

Backtest window: `2026-03-29T13:46:00Z` to `2026-04-25T13:45:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "ETH 15m VWAP Divergence (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXETH15M
risk:
  max_position: 12
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 10.0
loop:
  interval: 30
edge:
  eth:
    provider: coinbase
    symbol: ETH-USD
    fields: [price, vwap_1h, change_5m, change_15m]
    refresh: 10s
rules:
  - name: above_vwap_long
    when:
      all:
        - field: edge.eth.price
          op: ">"
          value_field: edge.eth.vwap_1h
        - field: edge.eth.change_15m
          op: ">"
          value: 0.003
        - field: price
          op: ">"
          value: 0.30
        - field: price
          op: "<"
          value: 0.60
    action: buy_yes
    size: 4
  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
        - field: price
          op: ">"
          value: 0.80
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/eth-15m-vwap-divergence-coinbase-edge-fa1ea4d85871
