# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-21d71e8e5868) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-161.04 |
| ROI on risk capital | -2684.00% |
| Sharpe | -0.01 |
| Win rate | 38.31% |
| Max drawdown | $-171.96 |
| Trades | 5602 |

Backtest window: `2026-04-05T04:14:00Z` to `2026-05-05T04:14:00Z`.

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
  price_floor: 0.20
  price_ceiling: 0.80
  max_loss: 4.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, sma_20_1m]
    refresh: 10s

rules:

  # --- BUY YES (slight dip in flat market) ---
  - name: small_dip_yes
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: -0.002
        - field: edge.btc.change_5m
          op: "<"
          value: 0.002
        - field: price
          op: "<"
          value: 0.45
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 2

  # --- BUY NO (slight pop in flat market) ---
  - name: small_pop_no
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: -0.002
        - field: edge.btc.change_5m
          op: "<"
          value: 0.002
        - field: price
          op: ">"
          value: 0.55
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 2

  # --- QUICK PROFIT ---
  - name: take_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 1.0
    action: sell_all

  # --- EXIT IF BREAKOUT STARTS ---
  - name: exit_if_trending_up
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: ">"
          value: 0.004
    action: sell_all

  - name: exit_if_trending_down
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: "<"
          value: -0.004
    action: sell_all

  # --- HARD STOP ---
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.0
    action: sell_all

  # --- EXIT BEFORE EXPIRY ---
  - name: exit_near_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "45s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-21d71e8e5868
