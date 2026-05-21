# BTC Hourly Reversion

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-hourly-reversion-5494aa44b694) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-189.62 |
| ROI on risk capital | -948.10% |
| Sharpe | -0.02 |
| Win rate | 9.73% |
| Max drawdown | $-233.35 |
| Trades | 1795 |

Backtest window: `2026-03-30T22:01:00Z` to `2026-04-29T21:23:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC Hourly Reversion"
strategy: custom
market:
  series_ticker: KXBTC
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [change_5m, change_15m, vwap_1h]
    refresh: 5s
rules:
  - name: enter_yes_tier1
    when:
      all:
        - field: price
          op: "<="
          value: 0.20
        - field: price
          op: ">="
          value: 0.05
        - field: spread
          op: "<"
          value: 0.02
        - field: volume
          op: ">"
          value: 10
        - field: edge.btc.change_5m
          op: ">"
          value: 0.2
        - field: edge.btc.change_15m
          op: ">"
          value: 0
        - field: edge.btc.vwap_1h
          op: ">"
          value: 0
    action: buy_yes
    size: 2
  - name: enter_yes_tier2
    when:
      all:
        - field: price
          op: "<="
          value: 0.15
        - field: price
          op: ">="
          value: 0.05
        - field: spread
          op: "<"
          value: 0.02
        - field: edge.btc.change_5m
          op: ">"
          value: 0.2
        - field: edge.btc.change_15m
          op: ">"
          value: 0
    action: buy_yes
    size: 2
  - name: enter_yes_tier3
    when:
      all:
        - field: price
          op: "<="
          value: 0.10
        - field: price
          op: ">="
          value: 0.05
        - field: edge.btc.change_5m
          op: ">"
          value: 0
        - field: edge.btc.change_15m
          op: ">"
          value: -0.3
    action: buy_yes
    size: 3
  - name: enter_no_tier1
    when:
      all:
        - field: price
          op: ">="
          value: 0.80
        - field: price
          op: "<="
          value: 0.95
        - field: spread
          op: "<"
          value: 0.02
        - field: volume
          op: ">"
          value: 10
        - field: edge.btc.change_5m
          op: "<"
          value: -0.2
        - field: edge.btc.change_15m
          op: "<"
          value: 0
        - field: edge.btc.vwap_1h
          op: "<"
          value: 0
    action: buy_no
    size: 2
  - name: enter_no_tier2
    when:
      all:
        - field: price
          op: ">="
          value: 0.85
        - field: price
          op: "<="
          value: 0.95
        - field: spread
          op: "<"
          value: 0.02
        - field: edge.btc.change_5m
          op: "<"
          value: -0.2
        - field: edge.btc.change_15m
          op: "<"
          value: 0
    action: buy_no
    size: 2
  - name: enter_no_tier3
    when:
      all:
        - field: price
          op: ">="
          value: 0.90
        - field: price
          op: "<="
          value: 0.95
        - field: edge.btc.change_5m
          op: "<"
          value: 0
        - field: edge.btc.change_15m
          op: "<"
          value: 0.3
    action: buy_no
    size: 3
  - name: exit_partial_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 1.00
    action: sell_all
    size: 0.5
  - name: exit_take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 2.50
    action: sell_all
  - name: exit_stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -4.00
    action: sell_all
  - name: exit_time_decay
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "5m"
    action: sell_all
  - name: guard_no_liquidity
    when:
      all:
        - field: spread
          op: ">"
          value: 0.05
    action: skip

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-hourly-reversion-5494aa44b694
