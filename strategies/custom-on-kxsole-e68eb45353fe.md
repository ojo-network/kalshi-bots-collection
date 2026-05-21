# Custom on KXSOLE

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxsole-e68eb45353fe) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-20.83 |
| ROI on risk capital | -104.15% |
| Sharpe | -0.01 |
| Win rate | 53.73% |
| Max drawdown | $-29.13 |
| Trades | 134 |

Backtest window: `2026-03-28T09:53:00Z` to `2026-04-24T00:07:00Z`.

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
  series_ticker: "KXSOLE"

risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 15.0

loop:
  interval: 15

edge:
  sol:
    provider: coinbase
    symbol: SOL-USD
    fields:
      - price
      - vwap_1h
      - ema_12_1m
      - sma_20_1m
      - change_15m
    refresh: 15s

rules:
  - name: bullish_entry
    when:
      all:
        - field: edge.sol.price
          op: ">"
          value_field: edge.sol.vwap_1h
        - field: edge.sol.ema_12_1m
          op: ">"
          value_field: edge.sol.sma_20_1m
        - field: edge.sol.change_15m
          op: ">"
          value: 0.003
        - field: spread
          op: "<"
          value: 0.08
        - field: time_to_expiry
          op: ">"
          value: "20m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 8

  - name: bearish_entry
    when:
      all:
        - field: edge.sol.price
          op: "<"
          value_field: edge.sol.vwap_1h
        - field: edge.sol.ema_12_1m
          op: "<"
          value_field: edge.sol.sma_20_1m
        - field: edge.sol.change_15m
          op: "<"
          value: -0.003
        - field: spread
          op: "<"
          value: 0.08
        - field: time_to_expiry
          op: ">"
          value: "20m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 8

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 6.0
    action: sell_all

  - name: expiry_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "10m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -8.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxsole-e68eb45353fe
