# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-9e0d1371518b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$8,946.74 |
| ROI on risk capital | 44733.70% |
| Sharpe | 0.10 |
| Win rate | 77.18% |
| Max drawdown | $-9.62 |
| Trades | 21277 |

Backtest window: `2026-04-05T19:05:00Z` to `2026-05-05T19:05:00Z`.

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
  price_floor: 0.05
  price_ceiling: 0.95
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
          value: 0.002
        - field: price
          op: "<"
          value: 0.90
        - field: spread
          op: "<"
          value: 0.03
    action: buy_yes
    size: 5

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 5.0
        - field: price
          op: ">"
          value: 0.85
    action: sell_all

  - name: exit_on_velocity_collapse
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.005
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-9e0d1371518b
