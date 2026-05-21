# Custom on KXBTC-26MAY0817

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc-26may0817-4f000379e574) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $0.00 |
| ROI on risk capital | 0.00% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $0.00 |
| Trades | 0 |

Backtest window: `2026-04-08T20:22:00Z` to `2026-05-08T20:22:00Z`.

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
  event_ticker: "KXBTC-26MAY0817"
risk:
  max_position: 10
  price_floor: 0.95
  price_ceiling: 0.99
loop:
  interval: 60
rules:
  - name: entry_no_tail
    when:
      all:
        - field: price
          op: ">="
          value: 0.95
        - field: spread
          op: "<"
          value: 0.05
    action: buy_no
    size: 5
  - name: bail_if_tail_heats
    when:
      all:
        - field: price
          op: "<"
          value: 0.85
    action: sell_all
  - name: exit_on_settlement
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1h"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc-26may0817-4f000379e574
