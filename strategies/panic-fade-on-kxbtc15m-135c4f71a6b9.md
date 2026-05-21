# Panic Fade on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-135c4f71a6b9) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot watches for sharp news-driven moves, then places a contrarian order expecting the market to retrace.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-422.34 |
| ROI on risk capital | -4692.67% |
| Sharpe | -0.04 |
| Win rate | 66.28% |
| Max drawdown | $-430.66 |
| Trades | 9220 |

Backtest window: `2026-04-01T20:00:00Z` to `2026-05-01T20:00:00Z`.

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
  max_position: 9
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 6.0
loop:
  interval: 15
params:
  panic_threshold: 0.06
  fade_size: 3
  recovery_exit: 0.04
  max_fades: 3
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/panic-fade-on-kxbtc15m-135c4f71a6b9
