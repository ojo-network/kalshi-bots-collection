# UFC Contrarian Panic Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/ufc-contrarian-panic-fade-228b50d65a50) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot watches for sharp news-driven moves, then places a contrarian order expecting the market to retrace.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-15.85 |
| ROI on risk capital | -158.50% |
| Sharpe | -0.04 |
| Win rate | 9.09% |
| Max drawdown | $-17.03 |
| Trades | 22 |

Backtest window: `2026-03-28T17:36:00Z` to `2026-04-19T02:06:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** panic_fade
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "UFC Contrarian Panic Fade"
strategy: panic_fade
market:
  series_ticker: KXUFCMOV
risk:
  max_position: 10
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 10.0
loop:
  interval: 60
params:
  panic_threshold: 0.12
  fade_size: 4
  recovery_exit: 0.20
  max_fades: 3

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/ufc-contrarian-panic-fade-228b50d65a50
