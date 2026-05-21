# BTC Reversion Scaled

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-reversion-scaled-83d6064fe013) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-848.94 |
| ROI on risk capital | -4244.70% |
| Sharpe | -0.02 |
| Win rate | 19.32% |
| Max drawdown | $-861.61 |
| Trades | 12219 |

Backtest window: `2026-03-30T16:25:00Z` to `2026-04-29T16:25:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC Reversion Scaled"
strategy: custom
market:
  series_ticker: KXBTC15M
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 12.0
loop:
  interval: 10
rules:
  - name: enter_yes_tier1
    when:
      all:
        - field: price
          op: "<="
          value: 0.20
        - field: spread
          op: "<"
          value: 0.03
        - field: volume
          op: ">"
          value: 0
    action: buy_yes
    size: 3
  - name: enter_yes_tier2
    when:
      all:
        - field: price
          op: "<="
          value: 0.15
        - field: spread
          op: "<"
          value: 0.03
    action: buy_yes
    size: 3
  - name: enter_yes_tier3
    when:
      all:
        - field: price
          op: "<="
          value: 0.10
    action: buy_yes
    size: 4
  - name: enter_no_tier1
    when:
      all:
        - field: price
          op: ">="
          value: 0.80
        - field: spread
          op: "<"
          value: 0.03
        - field: volume
          op: ">"
          value: 0
    action: buy_no
    size: 3
  - name: enter_no_tier2
    when:
      all:
        - field: price
          op: ">="
          value: 0.85
        - field: spread
          op: "<"
          value: 0.03
    action: buy_no
    size: 3
  - name: enter_no_tier3
    when:
      all:
        - field: price
          op: ">="
          value: 0.90
    action: buy_no
    size: 4
  - name: exit_take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all
  - name: exit_stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -8.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-reversion-scaled-83d6064fe013
