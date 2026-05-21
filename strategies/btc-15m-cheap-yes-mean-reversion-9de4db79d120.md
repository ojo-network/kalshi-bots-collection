# BTC 15m Cheap-YES Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-15m-cheap-yes-mean-reversion-9de4db79d120) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-109.67 |
| ROI on risk capital | -731.13% |
| Sharpe | 0.00 |
| Win rate | 8.55% |
| Max drawdown | $-178.21 |
| Trades | 1824 |

Backtest window: `2026-03-28T14:30:00Z` to `2026-04-25T14:30:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** mean_reversion
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC 15m Cheap-YES Mean Reversion"
strategy: mean_reversion
market:
  series_ticker: KXBTC15M
risk:
  max_position: 15
  price_floor: 0.05
  price_ceiling: 0.45
  max_loss: 12.0
loop:
  interval: 30
params:
  entry_low: 0.10
  entry_high: 0.22
  exit_target: 0.38
  cooldown: 120

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-15m-cheap-yes-mean-reversion-9de4db79d120
