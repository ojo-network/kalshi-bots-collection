# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0f8d4f5dbe3d) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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

Backtest window: `2026-04-05T04:15:00Z` to `2026-05-05T04:15:00Z`.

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
  max_position: 6
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 6.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, change_15m, sma_20_1m]
    refresh: 10s

rules:

  # --- LATE LONG (momentum in final 3m window) ---
  - name: late_yes
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3m"
        - field: time_to_expiry
          op: ">"
          value: "45s"
        - field: edge.btc.change_5m
          op: ">"
          value: 0.003
        - field: edge.btc.change_15m
          op: ">"
          value: 0.002
        - field: price
          op: ">"
          value: 0.58
        - field: price
          op: "<"
          value: 0.72
        - field: spread
          op: "<"
          value: 0.02
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 3

  # --- LATE SHORT (momentum in final 3m window) ---
  - name: late_no
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3m"
        - field: time_to_expiry
          op: ">"
          value: "45s"
        - field: edge.btc.change_5m
          op: "<"
          value: -0.003
        - field: edge.btc.change_15m
          op: "<"
          value: -0.002
        - field: price
          op: "<"
          value: 0.42
        - field: price
          op: ">"
          value: 0.28
        - field: spread
          op: "<"
          value: 0.02
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 3

  # --- TAKE PROFIT ---
  - name: take_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 2.5
    action: sell_all

  # --- HARD STOP ---
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -4.0
    action: sell_all

  # --- EXIT BEFORE EXPIRY ---
  - name: exit_near_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "35s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0f8d4f5dbe3d
