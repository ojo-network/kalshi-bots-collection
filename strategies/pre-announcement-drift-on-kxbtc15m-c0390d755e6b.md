# Pre-announcement Drift on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/pre-announcement-drift-on-kxbtc15m-c0390d755e6b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot participates in pre-release drift on economics markets while spreads are tight, then sits out the data release.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $0.00 |
| ROI on risk capital | 0.00% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $0.00 |
| Trades | 0 |

Backtest window: `2026-03-29T00:01:00Z` to `2026-04-20T00:00:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** pre_announcement_drift
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: pre_announcement_drift
market:
  series_ticker: KXBTC15M
risk:
  max_position: 1000
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  entry_hours_before: 12
  blackout_minutes_before: 30

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/pre-announcement-drift-on-kxbtc15m-c0390d755e6b
