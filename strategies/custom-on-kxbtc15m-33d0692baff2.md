# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-33d0692baff2) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-106.03 |
| ROI on risk capital | -1060.30% |
| Sharpe | 0.00 |
| Win rate | 43.58% |
| Max drawdown | $-165.65 |
| Trades | 5062 |

Backtest window: `2026-04-15T15:45:00Z` to `2026-05-15T15:45:00Z`.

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
  max_position: 10
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 5.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields:
      - change_5m
      - change_15m
      - sma_20_1m
      - ema_12_1m
    refresh: 5s
rules:
  - name: buy_yes_on_fast_cross
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_15m
          op: ">"
          value: 0
        - field: price
          op: "<"
          value: 0.55
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: buy_no_on_fast_cross
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_15m
          op: "<"
          value: 0
        - field: price
          op: ">"
          value: 0.45
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 5

  - name: take_profit_yes
    when:
      all:
        - field: price
          op: ">"
          value: 0.75
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: take_profit_no
    when:
      all:
        - field: price
          op: "<"
          value: 0.25
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: trend_reversal_exit
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: "<"
          value: -0.10
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: time_stop
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "3m"
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-33d0692baff2
