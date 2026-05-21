# Spread Capture on KXNASDAQ100-26MAY15H1600

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/spread-capture-on-kxnasdaq100-26may15h1600-e54f9f48951d) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$29.94 |
| ROI on risk capital | 29.94% |
| Sharpe | 0.05 |
| Win rate | 84.62% |
| Max drawdown | $-87.70 |
| Trades | 2613 |

Backtest window: `2026-04-16T20:00:00Z` to `2026-05-14T20:35:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: spread_capture

market:
  event_ticker: "KXNASDAQ100-26MAY15H1600"

risk:
  max_position: 100
  price_floor: 0.03
  price_ceiling: 0.97
  max_loss: 2500.0

loop:
  interval: 60

params:
  spread_floor: 0.03
  order_count: 3
  post_only: true
  refresh_on_fill: true
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/spread-capture-on-kxnasdaq100-26may15h1600-e54f9f48951d
