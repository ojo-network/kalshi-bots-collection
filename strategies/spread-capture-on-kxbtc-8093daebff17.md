# Spread Capture on KXBTC

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/spread-capture-on-kxbtc-8093daebff17) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$1,550.58 |
| ROI on risk capital | 3101.16% |
| Sharpe | 0.03 |
| Win rate | 100.00% |
| Max drawdown | $-42.38 |
| Trades | 47420 |

Backtest window: `2026-04-11T21:01:00Z` to `2026-05-11T20:51:00Z`.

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
  series_ticker: KXBTC
risk:
  max_position: 50
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 30
params:
  spread_floor: 0.05
  order_count: 3
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/spread-capture-on-kxbtc-8093daebff17
