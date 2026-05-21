# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-f4fadccd47fd) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$2,757.55 |
| ROI on risk capital | 13787.75% |
| Sharpe | 0.02 |
| Win rate | 52.62% |
| Max drawdown | $-161.83 |
| Trades | 10924 |

Backtest window: `2026-04-17T18:40:00Z` to `2026-05-17T18:40:00Z`.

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
  max_position: 20
  price_floor: 0.10
  price_ceiling: 0.75
  max_loss: 15.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 10s

rules:
  - name: buy_on_velocity
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.02
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "<"
          value: 20
        - field: price
          op: ">"
          value: 0.10
        - field: price
          op: "<"
          value: 0.75
    action: buy_yes
    size: 5

  - name: reentry_pullback
    when:
      all:
        - field: price
          op: "<"
          value: 0.45
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.02
        - field: time_to_expiry
          op: ">"
          value: "3m"
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "<"
          value: 20
    action: buy_yes
    size: 5

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 8.0
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: cancel_on_decay
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
        - field: position_size
          op: "=="
          value: 0
    action: cancel_all

  - name: exit_expiry
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -10.0
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-f4fadccd47fd
