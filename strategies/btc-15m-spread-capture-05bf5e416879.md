# BTC 15m Spread Capture

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-15m-spread-capture-05bf5e416879) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$378.95 |
| ROI on risk capital | 1894.75% |
| Sharpe | 0.03 |
| Win rate | 91.36% |
| Max drawdown | $-6.40 |
| Trades | 115251 |

Backtest window: `2026-03-30T15:59:00Z` to `2026-04-29T15:59:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC 15m Spread Capture"
strategy: spread_capture
market:
  series_ticker: KXBTC15M
risk:
  max_position: 20
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 12.0
loop:
  interval: 10
params:
  spread_floor: 0.01
  order_count: 4
  post_only: true
  refresh_on_fill: true
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-15m-spread-capture-05bf5e416879
