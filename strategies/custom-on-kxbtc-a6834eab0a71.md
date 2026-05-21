# Custom on KXBTC

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc-a6834eab0a71) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-4,247.55 |
| ROI on risk capital | -7079.25% |
| Sharpe | -0.03 |
| Win rate | 18.61% |
| Max drawdown | $-4,338.92 |
| Trades | 1819 |

Backtest window: `2026-04-11T22:01:00Z` to `2026-05-11T22:01:00Z`.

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
  series_ticker: KXBTC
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc-a6834eab0a71
