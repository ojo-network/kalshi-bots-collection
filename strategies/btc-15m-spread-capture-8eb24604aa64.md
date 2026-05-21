# BTC 15m Spread Capture

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-15m-spread-capture-8eb24604aa64) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$239.05 |
| ROI on risk capital | 1195.25% |
| Sharpe | 0.04 |
| Win rate | 98.14% |
| Max drawdown | $-18.86 |
| Trades | 23890 |

Backtest window: `2026-03-29T00:02:00Z` to `2026-04-28T00:02:00Z`.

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
  interval: 30
params:
  spread_floor: 0.03
  order_count: 2
  post_only: true
  refresh_on_fill: true
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-15m-spread-capture-8eb24604aa64
