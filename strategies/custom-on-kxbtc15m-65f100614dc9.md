# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-65f100614dc9) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$2,586.00 |
| ROI on risk capital | 25860.00% |
| Sharpe | 0.05 |
| Win rate | 79.19% |
| Max drawdown | $-1.87 |
| Trades | 4566 |

Backtest window: `2026-04-05T20:45:00Z` to `2026-05-05T20:45:00Z`.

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
  price_floor: 0.05
  price_ceiling: 0.60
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
          value: 0.60
        - field: price
          op: ">"
          value: 0.05
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "11m"
    action: buy_yes
    size: 10

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
        - field: price
          op: ">"
          value: 0.75
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -2.0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-65f100614dc9
