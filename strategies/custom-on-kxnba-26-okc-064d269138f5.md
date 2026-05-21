# Custom on KXNBA-26-OKC

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxnba-26-okc-064d269138f5) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-0.71 |
| ROI on risk capital | -3.55% |
| Sharpe | -0.06 |
| Win rate | 0.00% |
| Max drawdown | $-0.71 |
| Trades | 5 |

Backtest window: `2026-04-08T09:08:00Z` to `2026-04-09T09:04:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: custom
market:
  ticker: "KXNBA-26-OKC"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 30
rules:
  - name: dip_buy
    when:
      all:
        - field: price
          op: "<"
          value: 0.50
        - field: time_to_expiry
          op: ">"
          value: "7d"
        - field: position_size
          op: "<"
          value: 20
    action: buy_yes
    size: 5

  - name: take_profit
    when:
      all:
        - field: price
          op: ">"
          value: 0.60
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -10.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxnba-26-okc-064d269138f5
