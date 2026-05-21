# BNB 15m Wide-Spread Market Making

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/bnb-15m-wide-spread-market-making-43aa371728ae) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$61.25 |
| ROI on risk capital | 408.33% |
| Sharpe | 0.05 |
| Win rate | 100.00% |
| Max drawdown | $-8.57 |
| Trades | 2945 |

Backtest window: `2026-04-23T15:14:00Z` to `2026-04-24T15:14:00Z`.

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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/bnb-15m-wide-spread-market-making-43aa371728ae
