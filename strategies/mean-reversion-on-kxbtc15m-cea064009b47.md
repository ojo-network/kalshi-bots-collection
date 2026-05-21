# Mean Reversion on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-cea064009b47) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-98.02 |
| ROI on risk capital | -4901.00% |
| Sharpe | -0.11 |
| Win rate | 9.04% |
| Max drawdown | $-104.65 |
| Trades | 4512 |

Backtest window: `2026-04-10T16:32:00Z` to `2026-05-10T16:32:00Z`.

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
  series_ticker: "KXBTC15M"
risk:
  max_position: 2
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 1.00
loop:
  interval: 10
params:
  entry_low: 0.12
  entry_high: 0.88
  exit_target: 0.50
  cooldown: 60

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc15m-cea064009b47
