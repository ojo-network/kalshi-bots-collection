# Spread Capture on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/spread-capture-on-kxbtc15m-3817045263d9) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$1,504.00 |
| ROI on risk capital | 1504.00% |
| Sharpe | 0.03 |
| Win rate | 99.61% |
| Max drawdown | $-46.00 |
| Trades | 307130 |

Backtest window: `2026-03-29T00:00:00Z` to `2026-04-20T00:00:00Z`.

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
  series_ticker: KXBTC15M
risk:
  max_position: 100
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  spread_floor: 0.02
  order_count: 2
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/spread-capture-on-kxbtc15m-3817045263d9
