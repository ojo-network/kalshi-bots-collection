# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-f4df87e1c449) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$152.62 |
| ROI on risk capital | 7631.00% |
| Sharpe | 0.01 |
| Win rate | 57.03% |
| Max drawdown | $-17.25 |
| Trades | 3696 |

Backtest window: `2026-04-09T09:01:00Z` to `2026-05-09T06:30:00Z`.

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
  max_position: 2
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
  - name: buy_no_on_dump
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.003
        - field: price
          op: "<"
          value: 0.70
        - field: price
          op: ">"
          value: 0.10
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "12m"
    action: buy_no
    size: 2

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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-f4df87e1c449
