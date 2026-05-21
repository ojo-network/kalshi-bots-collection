# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-d0d221d7b9ed) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$0.87 |
| ROI on risk capital | 14.50% |
| Sharpe | 0.01 |
| Win rate | 57.14% |
| Max drawdown | $-0.16 |
| Trades | 14 |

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
  max_loss: 5.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, change_15m, sma_20_1m]
    refresh: 10s

rules:

  # --- LONG (ride upward drift, not spike) ---
  - name: long_drift
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: 0.003
        - field: edge.btc.change_15m
          op: ">"
          value: 0.006
        - field: edge.btc.price
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: price
          op: "<"
          value: 0.65
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 2

  # --- SHORT (ride downward drift) ---
  - name: short_drift
    when:
      all:
        - field: edge.btc.change_5m
          op: "<"
          value: -0.003
        - field: edge.btc.change_15m
          op: "<"
          value: -0.006
        - field: edge.btc.price
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: price
          op: ">"
          value: 0.35
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 2

  # --- TAKE SMALL PROFITS ---
  - name: take_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 1.2
    action: sell_all

  # --- EXIT IF TREND WEAKENS ---
  - name: exit_trend_loss_long
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: "<"
          value: 0.0
    action: sell_all

  - name: exit_trend_loss_short
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: ">"
          value: 0.0
    action: sell_all

  # --- HARD STOP ---
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.5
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-d0d221d7b9ed
