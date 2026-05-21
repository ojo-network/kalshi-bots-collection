# UFC Conservative Market Making

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/ufc-conservative-market-making-13f6b35d772c) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$18.06 |
| ROI on risk capital | 150.50% |
| Sharpe | 0.03 |
| Win rate | 93.18% |
| Max drawdown | $-31.08 |
| Trades | 1100 |

Backtest window: `2026-03-28T17:36:00Z` to `2026-04-18T19:29:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "UFC Conservative Market Making"
strategy: spread_capture
market:
  series_ticker: KXUFCMOV
risk:
  max_position: 12
  price_floor: 0.20
  price_ceiling: 0.80
  max_loss: 10.0
loop:
  interval: 60
params:
  spread_floor: 0.08
  order_count: 2
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/ufc-conservative-market-making-13f6b35d772c
