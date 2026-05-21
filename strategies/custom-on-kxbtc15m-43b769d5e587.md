# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-43b769d5e587) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-900.64 |
| ROI on risk capital | -9006.40% |
| Sharpe | 0.03 |
| Win rate | 59.53% |
| Max drawdown | $-977.40 |
| Trades | 9006 |

Backtest window: `2026-04-16T00:38:00Z` to `2026-05-16T00:38:00Z`.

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
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 6.0
loop:
  interval: 10
rules:
  - name: buy_yes_at_55
    when:
      all:
        - field: price
          op: "<="
          value: 0.55
        - field: time_to_expiry
          op: ">"
          value: "3m"
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 5

  - name: sell_at_60
    when:
      all:
        - field: price
          op: ">="
          value: 0.60
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: price
          op: "<="
          value: 0.50
    action: sell_all

  - name: time_flush
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-43b769d5e587
