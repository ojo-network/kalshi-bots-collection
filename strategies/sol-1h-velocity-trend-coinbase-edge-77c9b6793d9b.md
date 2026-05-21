# SOL 1h Velocity Trend (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/sol-1h-velocity-trend-coinbase-edge-77c9b6793d9b) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$1.31 |
| ROI on risk capital | 16.38% |
| Sharpe | 0.01 |
| Win rate | 100.00% |
| Max drawdown | $-1.38 |
| Trades | 2 |

Backtest window: `2026-04-01T07:02:00Z` to `2026-05-01T02:50:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "SOL 1h Velocity Trend (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXSOLE
risk:
  max_position: 8
  price_floor: 0.20
  price_ceiling: 0.65
  max_loss: 6.0
loop:
  interval: 60
edge:
  sol:
    provider: coinbase
    symbol: SOL-USD
    fields: [price, vwap_1h, change_5m, change_15m]
    refresh: 20s
rules:
  - name: trend_long
    when:
      all:
        - field: edge.sol.price
          op: ">"
          value_field: edge.sol.vwap_1h
        - field: edge.sol.change_5m
          op: ">"
          value: 0.006
        - field: edge.sol.change_15m
          op: ">"
          value: 0.010
        - field: price
          op: ">"
          value: 0.32
        - field: price
          op: "<"
          value: 0.55
    action: buy_yes
    size: 3
  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 1.5
        - field: price
          op: ">"
          value: 0.78
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -2.5
    action: sell_all
  - name: time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "10m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/sol-1h-velocity-trend-coinbase-edge-77c9b6793d9b
