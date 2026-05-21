# Custom on KXETH15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxeth15m-ac73b8ba3d25) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-963.57 |
| ROI on risk capital | -6423.80% |
| Sharpe | -0.03 |
| Win rate | 34.33% |
| Max drawdown | $-1,046.85 |
| Trades | 12184 |

Backtest window: `2026-03-29T00:16:00Z` to `2026-04-21T00:15:00Z`.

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
  series_ticker: "KXETH15M"

edge:
  eth:
    provider: coinbase
    symbol: ETH-USD
    fields: [price, ema_12_1m, sma_20_1m, vwap_1h]
    refresh: 10s

risk:
  max_position: 15
  price_floor: 0.05
  price_ceiling: 0.95

loop:
  interval: 10

rules:
  - name: momentum_up_entry
    when:
      all:
        - field: edge.eth.ema_12_1m
          op: ">"
          value_field: edge.eth.sma_20_1m
        - field: price
          op: "<"
          value: 0.85
    action: buy_yes
    size: 5

  - name: momentum_down_entry
    when:
      all:
        - field: edge.eth.ema_12_1m
          op: "<"
          value_field: edge.eth.sma_20_1m
        - field: price
          op: ">"
          value: 0.15
    action: buy_no
    size: 5

  - name: exit_near_expiry
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 5.0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -8.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxeth15m-ac73b8ba3d25
