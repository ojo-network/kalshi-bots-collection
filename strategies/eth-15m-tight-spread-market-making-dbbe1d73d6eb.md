# ETH 15m Tight-Spread Market Making

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/eth-15m-tight-spread-market-making-dbbe1d73d6eb) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This bot posts two-sided limit orders on your chosen market to capture the bid-ask spread plus Kalshi's maker rebate.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$12.00 |
| ROI on risk capital | 60.00% |
| Sharpe | 0.03 |
| Win rate | 95.45% |
| Max drawdown | $-14.20 |
| Trades | 862 |

Backtest window: `2026-04-23T15:15:00Z` to `2026-04-24T15:15:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** spread_capture
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "ETH 15m Tight-Spread Market Making"
strategy: spread_capture
market:
  series_ticker: KXETH15M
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/eth-15m-tight-spread-market-making-dbbe1d73d6eb
