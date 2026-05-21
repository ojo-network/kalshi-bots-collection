# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-f6aedd4c6b93) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$113.89 |
| ROI on risk capital | 1265.44% |
| Sharpe | 0.01 |
| Win rate | 39.60% |
| Max drawdown | $-71.25 |
| Trades | 6318 |

Backtest window: `2026-04-02T19:34:00Z` to `2026-05-02T19:34:00Z`.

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
  max_position: 9
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 2.5
loop:
  interval: 15

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, velocity_1m, sma_20_1m, ema_12_1m]
    refresh: 5s

rules:
  # --- Oversold fade tier 1: YES 0.15-0.30, velocity stalling, tight spread ---
  - name: fade_oversold_t1
    when:
      all:
        - field: price
          op: ">="
          value: 0.15
        - field: price
          op: "<"
          value: 0.30
        - field: edge.btc.velocity_1m
          op: ">="
          value: -0.5
        - field: position_size
          op: "<"
          value: 3
        - field: spread
          op: "<"
          value: 0.05
    action: buy_yes
    size: 3

  # --- Oversold fade tier 2: deeper but spot above EMA means structural support ---
  - name: fade_oversold_t2
    when:
      all:
        - field: price
          op: ">="
          value: 0.15
        - field: price
          op: "<"
          value: 0.22
        - field: edge.btc.price
          op: ">"
          value_field: edge.btc.ema_12_1m
        - field: position_size
          op: "<"
          value: 6
        - field: spread
          op: "<"
          value: 0.06
    action: buy_yes
    size: 3

  # --- Overbought fade tier 1: YES 0.70-0.85, velocity stalling ---
  - name: fade_overbought_t1
    when:
      all:
        - field: price
          op: ">"
          value: 0.70
        - field: price
          op: "<="
          value: 0.85
        - field: edge.btc.velocity_1m
          op: "<="
          value: 0.5
        - field: position_size
          op: "<"
          value: 3
        - field: spread
          op: "<"
          value: 0.05
    action: buy_no
    size: 3

  # --- Overbought fade tier 2: deeper spike, spot below EMA ---
  - name: fade_overbought_t2
    when:
      all:
        - field: price
          op: ">"
          value: 0.78
        - field: price
          op: "<="
          value: 0.85
        - field: edge.btc.price
          op: "<"
          value_field: edge.btc.ema_12_1m
        - field: position_size
          op: "<"
          value: 6
        - field: spread
          op: "<"
          value: 0.06
    action: buy_no
    size: 3

  # --- Take profit: only fire when we actually hold a position ---
  - name: exit_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 1.20
    action: sell_all

  # --- Exit on reversion to fair value ---
  - name: exit_par
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: price
          op: ">"
          value: 0.45
        - field: price
          op: "<"
          value: 0.55
    action: sell_all

  # --- Time stop: exit any position with under 2 minutes left ---
  - name: time_stop
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

  # --- Hard stop ---
  - name: stop_loss
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: "<"
          value: -2.5
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-f6aedd4c6b93
