# SOL Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/sol-mean-reversion-1d2b3e08a1b2) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,219.28 |
| ROI on risk capital | -12192.80% |
| Sharpe | 0.03 |
| Win rate | 10.67% |
| Max drawdown | $-1,223.12 |
| Trades | 4462 |

Backtest window: `2026-03-28T16:10:00Z` to `2026-04-25T16:10:00Z`.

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
strategy_name: "SOL Mean Reversion"
market:
  series_ticker: "KXSOL15M"
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
params:
  entry_low: 0.15
  entry_high: 0.85
  exit_target: 0.50
  cooldown: 60
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/sol-mean-reversion-1d2b3e08a1b2
