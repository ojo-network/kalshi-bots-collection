# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2e370a87ca03) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-290.94 |
| ROI on risk capital | -2909.40% |
| Sharpe | 0.00 |
| Win rate | 33.77% |
| Max drawdown | $-302.83 |
| Trades | 4874 |

Backtest window: `2026-03-31T18:45:00Z` to `2026-04-30T18:45:00Z`.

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
  series_ticker: KXBTC15M
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 10
rules:
  - name: enter_yes_below_25
    when:
      all:
        - field: price
          op: "<"
          value: 0.25
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: enter_no_above_75
    when:
      all:
        - field: price
          op: ">"
          value: 0.75
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 5

  - name: exit_reversion
    when:
      all:
        - field: price
          op: ">="
          value: 0.40
        - field: price
          op: "<="
          value: 0.60
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 2.0
        - field: position_size
          op: ">"
          value: 0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-2e370a87ca03
