# Spread Capture on KXPGATOUR-TRC26-RMCI

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/spread-capture-on-kxpgatour-trc26-rmci-0d2393249490) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$0.38 |
| ROI on risk capital | 1.90% |
| Sharpe | 0.04 |
| Win rate | 100.00% |
| Max drawdown | $-13.92 |
| Trades | 41 |

Backtest window: `2026-04-12T17:14:00Z` to `2026-04-28T00:08:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: spread_capture
market:
  ticker: "KXPGATOUR-TRC26-RMCI"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
params:
  spread_floor: 0.02
  order_count: 3
  post_only: true
  refresh_on_fill: true
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/spread-capture-on-kxpgatour-trc26-rmci-0d2393249490
