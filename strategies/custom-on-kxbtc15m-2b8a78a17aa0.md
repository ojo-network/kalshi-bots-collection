# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2b8a78a17aa0) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,131.78 |
| ROI on risk capital | -5658.90% |
| Sharpe | -0.03 |
| Win rate | 49.90% |
| Max drawdown | $-1,160.86 |
| Trades | 11171 |

Backtest window: `2026-04-15T20:28:00Z` to `2026-05-15T20:28:00Z`.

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
  max_loss: 10.0

loop:
  interval: 10

rules:
  - name: buy_yes_at_48
    when:
      all:
        - field: price
          op: "<="
          value: 0.48
        - field: position_size
          op: "<"
          value: 10
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_yes
    size: 5

  - name: buy_no_at_48
    when:
      all:
        - field: price
          op: ">="
          value: 0.52
        - field: position_size
          op: "<"
          value: 10
        - field: time_to_expiry
          op: ">"
          value: "5m"
    action: buy_no
    size: 5

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2b8a78a17aa0
