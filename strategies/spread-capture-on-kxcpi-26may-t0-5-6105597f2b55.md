# Spread Capture on KXCPI-26MAY-T0.5

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/spread-capture-on-kxcpi-26may-t0-5-6105597f2b55) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-10.82 |
| ROI on risk capital | -10.82% |
| Sharpe | -0.01 |
| Win rate | 0.00% |
| Max drawdown | $-11.80 |
| Trades | 201 |

Backtest window: `2026-04-15T18:54:00Z` to `2026-04-17T18:46:00Z`.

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
  ticker: "KXCPI-26MAY-T0.5"

risk:
  max_position: 100
  price_floor: 0.03
  price_ceiling: 0.97
  max_loss: 10.0

loop:
  interval: 60

params:
  spread_floor: 0.02
  order_count: 3
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/spread-capture-on-kxcpi-26may-t0-5-6105597f2b55
