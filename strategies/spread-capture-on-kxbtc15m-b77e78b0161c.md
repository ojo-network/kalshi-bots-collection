# Spread Capture on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/spread-capture-on-kxbtc15m-b77e78b0161c) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$581.40 |
| ROI on risk capital | 2907.00% |
| Sharpe | 0.05 |
| Win rate | 99.49% |
| Max drawdown | $-6.63 |
| Trades | 72572 |

Backtest window: `2026-03-27T18:16:00Z` to `2026-04-22T18:16:00Z`.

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
  series_ticker: "KXBTC15M"

risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 25.0

loop:
  interval: 10

params:
  spread_floor: 0.02
  order_count: 3
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/spread-capture-on-kxbtc15m-b77e78b0161c
