# NYC Tight-Spread Market Making

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/nyc-tight-spread-market-making-4c2523240f45) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$4.76 |
| ROI on risk capital | 19.04% |
| Sharpe | 0.01 |
| Win rate | 83.33% |
| Max drawdown | $-5.25 |
| Trades | 1224 |

Backtest window: `2026-03-26T16:06:00Z` to `2026-04-23T16:06:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "NYC Tight-Spread Market Making"
strategy: spread_capture
market:
  series_ticker: KXHIGHNY
risk:
  max_position: 25
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 15.0
loop:
  interval: 30
params:
  spread_floor: 0.02
  order_count: 2
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/nyc-tight-spread-market-making-4c2523240f45
