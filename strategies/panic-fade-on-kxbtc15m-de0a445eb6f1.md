# Panic Fade on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-de0a445eb6f1) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot watches for sharp news-driven moves, then places a contrarian order expecting the market to retrace.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-508.11 |
| ROI on risk capital | -101.62% |
| Sharpe | -0.01 |
| Win rate | 47.74% |
| Max drawdown | $-760.91 |
| Trades | 4374 |

Backtest window: `2026-03-29T00:01:00Z` to `2026-04-20T00:00:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** panic_fade
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: panic_fade
market:
  series_ticker: KXBTC15M
risk:
  max_position: 500
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  panic_threshold: 0.03
  fade_size: 20

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-de0a445eb6f1
