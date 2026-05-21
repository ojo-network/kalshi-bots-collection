# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-abd6c41f3fb4) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-2,251.17 |
| ROI on risk capital | -2251.17% |
| Sharpe | 0.01 |
| Win rate | 40.53% |
| Max drawdown | $-3,086.44 |
| Trades | 1870 |

Backtest window: `2026-03-28T00:00:00Z` to `2026-04-20T00:00:00Z`.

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
        - field: price
          op: <
          value: 0.45
        - field: spread
          op: ">"
          value: 0.02
        - field: volume
          op: ">"
          value: 500
    action: buy_yes
    size: 200
  - name: exit
    when:
      any:
        - field: price
          op: ">"
          value: 0.6
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-abd6c41f3fb4
