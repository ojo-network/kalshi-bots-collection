# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-03e301c2351b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-159.11 |
| ROI on risk capital | -1591.10% |
| Sharpe | -0.01 |
| Win rate | 19.02% |
| Max drawdown | $-170.78 |
| Trades | 3102 |

Backtest window: `2026-03-31T17:15:00Z` to `2026-04-30T17:15:00Z`.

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
  - name: enter_yes_below_15
    when:
      all:
        - field: price
          op: "<"
          value: 0.15
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: enter_no_above_85
    when:
      all:
        - field: price
          op: ">"
          value: 0.85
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
          value: 0.35
        - field: price
          op: "<="
          value: 0.65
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-03e301c2351b
