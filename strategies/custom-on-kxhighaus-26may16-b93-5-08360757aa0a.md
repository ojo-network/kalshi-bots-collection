# Custom on KXHIGHAUS-26MAY16-B93.5

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxhighaus-26may16-b93-5-08360757aa0a) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-18.59 |
| ROI on risk capital | -92.95% |
| Sharpe | -0.02 |
| Win rate | 0.00% |
| Max drawdown | $-18.64 |
| Trades | 50 |

Backtest window: `2026-04-16T03:51:00Z` to `2026-05-16T03:39:00Z`.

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
  ticker: "KXHIGHAUS-26MAY16-B93.5"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.99
loop:
  interval: 60
rules:
  - name: buy_no_at_94
    when:
      all:
        - field: price
          op: ">="
          value: 0.94
        - field: position_size
          op: "<"
          value: 20
    action: buy_no
    size: 5

  - name: sell_on_resolution
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "1h"
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxhighaus-26may16-b93-5-08360757aa0a
