# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-4bcbba30e4d7) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-232.07 |
| ROI on risk capital | -1160.35% |
| Sharpe | -0.03 |
| Win rate | 62.63% |
| Max drawdown | $-515.07 |
| Trades | 6718 |

Backtest window: `2026-03-27T17:15:00Z` to `2026-04-24T17:15:00Z`.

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

edge:
  btc: { provider: coinbase, symbol: BTC-USD, fields: [price, change_4h, vwap_1h], refresh: 10s }

risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 8.0

loop:
  interval: 10

rules:
  - name: buy_yes_4h_up
    when:
      all:
        - field: edge.btc.change_4h
          op: ">"
          value: 0
        - field: price
          op: "<"
          value: 0.65
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "<"
          value: 20
    action: buy_yes
    size: 5

  - name: take_profit
    when:
      all:
        - field: price
          op: ">"
          value: 0.70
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-4bcbba30e4d7
