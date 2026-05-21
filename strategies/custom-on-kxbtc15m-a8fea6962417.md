# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-a8fea6962417) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$4,583.18 |
| ROI on risk capital | 45831.80% |
| Sharpe | 0.08 |
| Win rate | 89.44% |
| Max drawdown | $-3.59 |
| Trades | 11476 |

Backtest window: `2026-04-20T22:53:00Z` to `2026-05-20T22:52:00Z`.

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
  max_position: 10
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 5.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 5s
rules:
  - name: buy_on_velocity
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.10
        - field: price
          op: "<"
          value: 0.85
        - field: price
          op: ">"
          value: 0.15
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 2.0
        - field: price
          op: ">"
          value: 0.80
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.0
    action: sell_all

  - name: exit_on_velocity_collapse
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.05
    action: sell_all

  - name: time_stop
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-a8fea6962417
