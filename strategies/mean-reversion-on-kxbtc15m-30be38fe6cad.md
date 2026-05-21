# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-30be38fe6cad) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-616.20 |
| ROI on risk capital | -6162.00% |
| Sharpe | 0.01 |
| Win rate | 15.96% |
| Max drawdown | $-705.20 |
| Trades | 5462 |

Backtest window: `2026-03-31T19:08:00Z` to `2026-04-30T19:08:00Z`.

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
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 10
params:
  entry_low: 0.20
  entry_high: 0.80
  exit_target: 0.50
  cooldown: 60
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-30be38fe6cad
