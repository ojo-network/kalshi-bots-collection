# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-d76a31885a9a) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-3,844.96 |
| ROI on risk capital | -3844.96% |
| Sharpe | -0.01 |
| Win rate | 28.46% |
| Max drawdown | $-4,334.95 |
| Trades | 2734 |

Backtest window: `2026-03-28T00:01:00Z` to `2026-04-20T00:00:00Z`.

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
  series_ticker: KXBTC15M
risk:
  max_position: 100
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 30
rules:
  - name: entry
    when:
      all:
        - field: time_to_expiry
          op: <
          value: 6h
        - field: price
          op: ">"
          value: 0.75
    action: buy_no
    size: 200
  - name: exit
    when:
      any:
        - field: price
          op: <
          value: 0.6
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-d76a31885a9a
