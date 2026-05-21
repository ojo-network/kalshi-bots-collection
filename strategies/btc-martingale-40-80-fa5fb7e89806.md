# BTC Martingale 40-80

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-martingale-40-80-fa5fb7e89806) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$29,470.36 |
| ROI on risk capital | 19646.91% |
| Sharpe | 0.09 |
| Win rate | 78.97% |
| Max drawdown | $-44.30 |
| Trades | 17812 |

Backtest window: `2026-04-14T16:30:00Z` to `2026-05-14T16:30:00Z`.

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
strategy_name: "BTC Martingale 40-80"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 150
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [velocity_1m]
    refresh: 5s
rules:
  - name: buy_yes_entry
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.167
        - field: price
          op: "<"
          value: 0.90
        - field: price
          op: ">"
          value: 0.05
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "3m"
    action: buy_yes
    size: 40

  - name: buy_no_entry
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.167
        - field: price
          op: ">"
          value: 0.10
        - field: price
          op: "<"
          value: 0.95
        - field: spread
          op: "<"
          value: 0.03
        - field: position_size
          op: "=="
          value: 0
        - field: time_to_expiry
          op: ">"
          value: "3m"
    action: buy_no
    size: 40

  - name: exit_closeout
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: time_to_expiry
          op: "<"
          value: "3m"
    action: sell_all

  - name: exit_profit_early
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: price
          op: ">"
          value: 0.88
        - field: time_to_expiry
          op: ">"
          value: "3m"
    action: sell_all

  - name: exit_pnl_target
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">"
          value: 5.0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: "<"
          value: -3.0
    action: sell_all

  - name: exit_on_velocity_reversal
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.05
    action: sell_all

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

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-martingale-40-80-fa5fb7e89806
