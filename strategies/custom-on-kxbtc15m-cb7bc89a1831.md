# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-cb7bc89a1831) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$104.99 |
| ROI on risk capital | 874.92% |
| Sharpe | 0.00 |
| Win rate | 46.93% |
| Max drawdown | $-76.73 |
| Trades | 12824 |

Backtest window: `2026-04-02T17:29:00Z` to `2026-05-02T17:29:00Z`.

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
  max_position: 12
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 3.0
loop:
  interval: 15

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [price, velocity_1m, sma_20_1m, ema_12_1m]
    refresh: 5s

rules:
  # --- Oversold fade, tier 1: YES < 0.35 and 1m velocity is non-negative (trend stalling) ---
  - name: fade_oversold_t1
    when:
      all:
        - field: price
          op: "<"
          value: 0.35
        - field: edge.btc.velocity_1m
          op: ">="
          value: 0
        - field: position_size
          op: "<"
          value: 3
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 3

  # --- Oversold fade, tier 2: deeper dislocation, no strict velocity requirement but price above EMA (potential bounce) ---
  - name: fade_oversold_t2
    when:
      all:
        - field: price
          op: "<"
          value: 0.28
        - field: edge.btc.price
          op: ">"
          value_field: edge.btc.ema_12_1m
        - field: position_size
          op: "<"
          value: 6
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 3

  # --- Oversold fade, tier 3: deep value, always take it ---
  - name: fade_oversold_t3
    when:
      all:
        - field: price
          op: "<"
          value: 0.20
        - field: position_size
          op: "<"
          value: 9
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 3

  # --- Overbought fade, tier 1: YES > 0.65 and velocity non-positive ---
  - name: fade_overbought_t1
    when:
      all:
        - field: price
          op: ">"
          value: 0.65
        - field: edge.btc.velocity_1m
          op: "<="
          value: 0
        - field: position_size
          op: "<"
          value: 3
        - field: spread
          op: "<"
          value: 0.04
    action: buy_no
    size: 3

  # --- Overbought fade, tier 2: deeper spike but price below EMA ---
  - name: fade_overbought_t2
    when:
      all:
        - field: price
          op: ">"
          value: 0.72
        - field: edge.btc.price
          op: "<"
          value_field: edge.btc.ema_12_1m
        - field: position_size
          op: "<"
          value: 6
        - field: spread
          op: "<"
          value: 0.04
    action: buy_no
    size: 3

  # --- Overbought fade, tier 3: deep value ---
  - name: fade_overbought_t3
    when:
      all:
        - field: price
          op: ">"
          value: 0.80
        - field: position_size
          op: "<"
          value: 9
        - field: spread
          op: "<"
          value: 0.04
    action: buy_no
    size: 3

  # --- Take profit: reversion past 0.48 (close to par) or $1.50 PnL ---
  - name: exit_profit
    when:
      any:
        - field: price
          op: ">"
          value: 0.48
        - field: unrealized_pnl
          op: ">"
          value: 1.50
    action: sell_all

  # --- Time stop: cut underwater positions at 3 minutes left ---
  - name: time_stop
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3m"
        - field: unrealized_pnl
          op: "<"
          value: 0
    action: sell_all

  # --- Hard stop ---
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-cb7bc89a1831
