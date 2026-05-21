# Mean Reversion on KXBTC-26MAY1117

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc-26may1117-252d5f2a90c0) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-465.70 |
| ROI on risk capital | -4657.00% |
| Sharpe | -0.05 |
| Win rate | 11.78% |
| Max drawdown | $-477.91 |
| Trades | 866 |

Backtest window: `2026-04-11T16:26:00Z` to `2026-05-11T16:26:00Z`.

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
  event_ticker: "KXBTC-26MAY1117"
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/mean-reversion-on-kxbtc-26may1117-252d5f2a90c0
