# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-676986df93d1) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-292.36 |
| ROI on risk capital | -1461.80% |
| Sharpe | -0.06 |
| Win rate | 35.60% |
| Max drawdown | $-300.35 |
| Trades | 4034 |

Backtest window: `2026-04-15T22:30:00Z` to `2026-05-15T22:30:00Z`.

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
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
rules:
  - name: buy_yes_at_45
    when:
      all:
        - field: price
          op: "<="
          value: 0.45
        - field: time_to_expiry
          op: ">"
          value: "13m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: buy_no_at_45
    when:
      all:
        - field: price
          op: ">="
          value: 0.55
        - field: time_to_expiry
          op: ">"
          value: "13m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 5

  - name: exit_profit_or_time
    when:
      any:
        - field: price
          op: ">="
          value: 0.60
        - field: time_to_expiry
          op: "<"
          value: "1m"
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-676986df93d1
