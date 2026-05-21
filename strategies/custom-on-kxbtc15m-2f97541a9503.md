# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2f97541a9503) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$8,384.35 |
| ROI on risk capital | 83843.50% |
| Sharpe | 0.06 |
| Win rate | 77.64% |
| Max drawdown | $-10.86 |
| Trades | 23638 |

Backtest window: `2026-04-05T15:30:00Z` to `2026-05-05T15:30:00Z`.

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
  max_loss: 10.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 5s
rules:
  - name: buy_yes_on_positive_velocity
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.0002
        - field: price
          op: "<"
          value: 0.85
        - field: spread
          op: "<"
          value: 0.03
    action: buy_yes
    size: 5

  - name: buy_no_on_negative_velocity
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.0002
        - field: price
          op: ">"
          value: 0.15
        - field: spread
          op: "<"
          value: 0.03
    action: buy_no
    size: 5

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all

  - name: exit_near_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2f97541a9503
