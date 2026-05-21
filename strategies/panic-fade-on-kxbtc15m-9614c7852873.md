# Panic Fade on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-9614c7852873) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot watches for sharp news-driven moves, then places a contrarian order expecting the market to retrace.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-652.05 |
| ROI on risk capital | -3260.25% |
| Sharpe | -0.01 |
| Win rate | 66.54% |
| Max drawdown | $-657.63 |
| Trades | 8590 |

Backtest window: `2026-04-01T10:22:00Z` to `2026-05-01T10:22:00Z`.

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
  series_ticker: "KXBTC15M"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 15.0
loop:
  interval: 10
params:
  panic_threshold: 0.08
  fade_size: 5
  recovery_exit: 0.04
  max_fades: 3
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-9614c7852873
