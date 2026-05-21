# BNB 15m Wide-Spread Market Making

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/bnb-15m-wide-spread-market-making-709a34f1561b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,933.32 |
| ROI on risk capital | -12888.80% |
| Sharpe | -0.37 |
| Win rate | 88.70% |
| Max drawdown | $-2,465.29 |
| Trades | 80941 |

Backtest window: `2026-03-28T16:23:00Z` to `2026-04-25T16:22:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BNB 15m Wide-Spread Market Making"
strategy: spread_capture
market:
  series_ticker: KXBNB15M
risk:
  max_position: 15
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 10.0
loop:
  interval: 30
params:
  spread_floor: 0.04
  order_count: 2
  post_only: true
  refresh_on_fill: true

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/bnb-15m-wide-spread-market-making-709a34f1561b
