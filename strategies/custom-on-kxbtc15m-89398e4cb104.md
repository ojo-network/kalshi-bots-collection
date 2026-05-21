# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-89398e4cb104) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-4.95 |
| ROI on risk capital | -82.50% |
| Sharpe | -0.01 |
| Win rate | 6.25% |
| Max drawdown | $-5.02 |
| Trades | 32 |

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
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 6.0

loop:
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, change_5m, sma_20_1m]
    refresh: 10s

rules:

  # --- FADE DUMP (buy YES after drop) ---
  - name: buy_dip_yes
    when:
      all:
        - field: edge.btc.change_5m
          op: "<"
          value: -0.006
        - field: price
          op: "<"
          value: 0.40
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 2

  # --- FADE SPIKE (buy NO after pump) ---
  - name: buy_spike_no
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: 0.006
        - field: price
          op: ">"
          value: 0.60
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 2

  # --- TAKE PROFIT QUICKLY ---
  - name: take_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 1.5
    action: sell_all

  # --- EXIT IF MOVE CONTINUES AGAINST YOU ---
  - name: stop_momentum_loss_long
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: "<"
          value: -0.01
    action: sell_all

  - name: stop_momentum_loss_short
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.change_5m
          op: ">"
          value: 0.01
    action: sell_all

  # --- HARD STOP LOSS ---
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
          value: "45s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-89398e4cb104
