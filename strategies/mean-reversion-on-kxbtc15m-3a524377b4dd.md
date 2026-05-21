# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-3a524377b4dd) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-536.11 |
| ROI on risk capital | -1072.22% |
| Sharpe | -0.02 |
| Win rate | 24.85% |
| Max drawdown | $-639.76 |
| Trades | 4386 |

Backtest window: `2026-03-28T23:59:00Z` to `2026-04-19T23:59:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: mean_reversion
market:
  series_ticker: KXBTC15M
risk:
  max_position: 50
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 300
params:
  entry_low: 0.25
  entry_high: 0.7
  cooldown: 30

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-3a524377b4dd
