# BTC Scalp Extremes

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-scalp-extremes-2ceac4d516ea) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-37.69 |
| ROI on risk capital | -753.80% |
| Sharpe | -0.02 |
| Win rate | 0.16% |
| Max drawdown | $-38.03 |
| Trades | 1242 |

Backtest window: `2026-04-12T13:18:00Z` to `2026-05-12T13:18:00Z`.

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
strategy_name: "BTC Scalp Extremes"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 5
  price_floor: 0.01
  price_ceiling: 0.99
loop:
  interval: 10
rules:
  - name: buy_no_at_extreme
    when:
      all:
        - field: price
          op: ">="
          value: 0.99
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 5

  - name: buy_yes_at_extreme
    when:
      all:
        - field: price
          op: "<="
          value: 0.01
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: hold_to_resolution
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
    action: skip

  - name: emergency_exit
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "10s"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-scalp-extremes-2ceac4d516ea
