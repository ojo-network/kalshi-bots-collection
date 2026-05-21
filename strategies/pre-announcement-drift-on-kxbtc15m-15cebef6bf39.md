# Pre-announcement Drift on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/pre-announcement-drift-on-kxbtc15m-15cebef6bf39) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot participates in pre-release drift on economics markets while spreads are tight, then sits out the data release.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-247.57 |
| ROI on risk capital | -495.14% |
| Sharpe | -0.02 |
| Win rate | 39.59% |
| Max drawdown | $-340.46 |
| Trades | 4148 |

Backtest window: `2026-03-28T23:59:00Z` to `2026-04-19T23:59:00Z`.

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
  max_position: 50
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 120
params:
  entry_hours_before: 12
  blackout_minutes_before: 0

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/pre-announcement-drift-on-kxbtc15m-15cebef6bf39
