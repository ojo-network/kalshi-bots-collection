# Panic Fade on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-66799e41e606) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot watches for sharp news-driven moves, then places a contrarian order expecting the market to retrace.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-509.23 |
| ROI on risk capital | -1018.46% |
| Sharpe | -0.03 |
| Win rate | 45.88% |
| Max drawdown | $-755.29 |
| Trades | 4194 |

Backtest window: `2026-03-29T00:00:00Z` to `2026-04-20T00:00:00Z`.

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
  max_position: 50
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  panic_threshold: 0.05
  fade_size: 20

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-66799e41e606
