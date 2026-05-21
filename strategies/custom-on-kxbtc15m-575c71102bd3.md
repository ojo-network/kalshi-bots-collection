# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-575c71102bd3) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$101.94 |
| ROI on risk capital | 107.31% |
| Sharpe | -0.01 |
| Win rate | 83.68% |
| Max drawdown | $-848.65 |
| Trades | 8971 |

Backtest window: `2026-03-29T04:10:00Z` to `2026-04-20T04:10:00Z`.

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
  series_ticker: "KXBTC15M"
risk:
  max_position: 95
  price_floor: 0.01
  price_ceiling: 0.99
loop:
  interval: 10
rules:
  - name: chase_top_buy_yes
    when:
      all:
        - field: price
          op: ">="
          value: 0.85
    action: buy_yes
    size: 20

  - name: chase_bottom_buy_no
    when:
      all:
        - field: price
          op: "<="
          value: 0.15
    action: buy_no
    size: 20

  - name: exit_too_late
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-575c71102bd3
