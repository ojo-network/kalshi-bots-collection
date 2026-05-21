# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-74a4f4c0468b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$318.81 |
| ROI on risk capital | 1594.05% |
| Sharpe | 0.00 |
| Win rate | 67.04% |
| Max drawdown | $-81.15 |
| Trades | 1934 |

Backtest window: `2026-03-29T01:11:00Z` to `2026-04-20T01:11:00Z`.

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
  btc: { provider: coinbase, symbol: BTC-USD, fields: [change_4h], refresh: 30s }

risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95

loop:
  interval: 30

rules:
  - name: momentum_up_entry
    when:
      all:
        - field: edge.btc.change_4h
          op: ">"
          value: 0.01
        - field: price
          op: "<"
          value: 0.70
    action: buy_yes
    size: 5

  - name: momentum_down_entry
    when:
      all:
        - field: edge.btc.change_4h
          op: "<"
          value: -0.01
        - field: price
          op: ">"
          value: 0.30
    action: buy_no
    size: 5

  - name: take_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all

  - name: stop_loss
    when:
      any:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-74a4f4c0468b
