# BTC 15M Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-15m-reversion-4d6462231b37) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-516.73 |
| ROI on risk capital | -5167.30% |
| Sharpe | -0.01 |
| Win rate | 11.59% |
| Max drawdown | $-599.60 |
| Trades | 4916 |

Backtest window: `2026-03-30T22:01:00Z` to `2026-04-29T22:00:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC 15M Reversion"
strategy: mean_reversion
market:
  event_ticker: KXBTC15M-26APR291845
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-15m-reversion-4d6462231b37
