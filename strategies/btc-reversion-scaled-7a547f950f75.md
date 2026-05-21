# BTC Reversion Scaled

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-reversion-scaled-7a547f950f75) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-317.49 |
| ROI on risk capital | -1587.45% |
| Sharpe | -0.01 |
| Win rate | 14.08% |
| Max drawdown | $-350.45 |
| Trades | 7866 |

Backtest window: `2026-03-30T16:57:00Z` to `2026-04-29T16:57:00Z`.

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
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [change_5m]
    refresh: 5s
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
        - field: edge.btc.change_5m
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
        - field: edge.btc.change_5m
          op: ">"
          value: 0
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
        - field: edge.btc.change_5m
          op: "<"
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
        - field: edge.btc.change_5m
          op: "<"
          value: 0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-reversion-scaled-7a547f950f75
