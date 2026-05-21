# BTC 15m Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-15m-fade-cfd330abf604) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot buys into extreme price moves (under $0.15 or over $0.85) expecting the market to revert toward the midpoint before settlement.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-602.61 |
| ROI on risk capital | -3013.05% |
| Sharpe | -0.03 |
| Win rate | 10.54% |
| Max drawdown | $-622.22 |
| Trades | 5448 |

Backtest window: `2026-03-30T16:57:00Z` to `2026-04-29T16:57:00Z`.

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
strategy_name: "BTC 15m Fade"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 20
  price_floor: 0.01
  price_ceiling: 0.99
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-15m-fade-cfd330abf604
