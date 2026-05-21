# Miami Wide-Spread Market Making

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/miami-wide-spread-market-making-e5069a969424) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$5.18 |
| ROI on risk capital | 25.90% |
| Sharpe | 0.01 |
| Win rate | 100.00% |
| Max drawdown | $-9.00 |
| Trades | 615 |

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
strategy_name: "Miami Wide-Spread Market Making"
strategy: spread_capture
market:
  series_ticker: KXHIGHMIA
risk:
  max_position: 20
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 12.0
loop:
  interval: 60
params:
  spread_floor: 0.04
  order_count: 3
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/miami-wide-spread-market-making-e5069a969424
