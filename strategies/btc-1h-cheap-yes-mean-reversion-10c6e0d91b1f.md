# BTC 1h Cheap-YES Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-1h-cheap-yes-mean-reversion-10c6e0d91b1f) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-107.50 |
| ROI on risk capital | -1075.00% |
| Sharpe | 0.02 |
| Win rate | 5.08% |
| Max drawdown | $-107.50 |
| Trades | 394 |

Backtest window: `2026-04-01T11:26:00Z` to `2026-05-01T11:26:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC 1h Cheap-YES Mean Reversion"
strategy: mean_reversion
market:
  series_ticker: KXBTC
risk:
  max_position: 10
  price_floor: 0.04
  price_ceiling: 0.20
  max_loss: 8.0
loop:
  interval: 60
params:
  entry_low: 0.05
  entry_high: 0.12
  exit_target: 0.22
  cooldown: 240

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-1h-cheap-yes-mean-reversion-10c6e0d91b1f
