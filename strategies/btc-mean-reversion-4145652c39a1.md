# BTC Mean Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-mean-reversion-4145652c39a1) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-461.51 |
| ROI on risk capital | -4615.10% |
| Sharpe | -0.04 |
| Win rate | 11.84% |
| Max drawdown | $-552.38 |
| Trades | 4966 |

Backtest window: `2026-04-15T04:15:00Z` to `2026-05-15T04:15:00Z`.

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
strategy_name: "BTC Mean Reversion"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 15.0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-mean-reversion-4145652c39a1
