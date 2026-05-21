# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-1593316324cb) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-90.38 |
| ROI on risk capital | -451.90% |
| Sharpe | 0.03 |
| Win rate | 50.20% |
| Max drawdown | $-258.36 |
| Trades | 4100 |

Backtest window: `2026-03-29T03:54:00Z` to `2026-04-20T03:54:00Z`.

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
  - name: momentum_long
    when:
      all:
        - field: edge.btc.change_4h
          op: ">"
          value: 0
        - field: price
          op: "<"
          value: 0.80
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 10

  - name: momentum_short
    when:
      all:
        - field: edge.btc.change_4h
          op: "<"
          value: 0
        - field: price
          op: ">"
          value: 0.20
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 10

  - name: exit_near_expiry
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "5m"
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-1593316324cb
