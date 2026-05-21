# Mean Reversion on KXBTC

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc-6531f0ffa6fe) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-550.41 |
| ROI on risk capital | -2752.05% |
| Sharpe | -0.04 |
| Win rate | 10.26% |
| Max drawdown | $-560.47 |
| Trades | 1014 |

Backtest window: `2026-03-30T12:25:00Z` to `2026-04-29T12:25:00Z`.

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
  series_ticker: "KXBTC"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 30
params:
  entry_low: 0.15
  entry_high: 0.85
  exit_target: 0.50
  cooldown: 60

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc-6531f0ffa6fe
