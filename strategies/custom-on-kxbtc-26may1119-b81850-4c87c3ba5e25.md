# Custom on KXBTC-26MAY1119-B81850

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc-26may1119-b81850-4c87c3ba5e25) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-4,299.68 |
| ROI on risk capital | -7166.13% |
| Sharpe | -0.10 |
| Win rate | 18.40% |
| Max drawdown | $-4,358.50 |
| Trades | 1820 |

Backtest window: `2026-04-11T22:24:00Z` to `2026-05-11T22:24:00Z`.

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
  ticker: KXBTC-26MAY1119-B81850
risk:
  max_position: 60
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 30
rules:
  - name: wide_spread_entry
    when:
      all:
        - field: spread
          op: ">="
          value: 0.05
        - field: position_size
          op: "<"
          value: 60
    action: buy_yes
    size: 20

  - name: cancel_tight_spread
    when:
      all:
        - field: spread
          op: "<"
          value: 0.05
    action: cancel_all

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 5.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc-26may1119-b81850-4c87c3ba5e25
