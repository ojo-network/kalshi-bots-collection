# SOL 15m Panic Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/sol-15m-panic-fade-3ffed865126b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot watches for sharp news-driven moves, then places a contrarian order expecting the market to retrace.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-847.08 |
| ROI on risk capital | -7059.00% |
| Sharpe | 0.05 |
| Win rate | 48.95% |
| Max drawdown | $-854.16 |
| Trades | 5806 |

Backtest window: `2026-03-28T17:28:00Z` to `2026-04-25T17:28:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** panic_fade
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "SOL 15m Panic Fade"
strategy: panic_fade
market:
  series_ticker: KXSOL15M
risk:
  max_position: 12
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 10.0
loop:
  interval: 30
params:
  panic_threshold: 0.10
  fade_size: 4
  recovery_exit: 0.18
  max_fades: 3

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/sol-15m-panic-fade-3ffed865126b
