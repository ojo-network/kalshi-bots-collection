# SOL 15m Momentum (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/sol-15m-momentum-coinbase-edge-9b99b3c84c68) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$18.71 |
| ROI on risk capital | 155.92% |
| Sharpe | 0.08 |
| Win rate | 90.48% |
| Max drawdown | $-3.28 |
| Trades | 47 |

Backtest window: `2026-04-23T15:15:00Z` to `2026-04-24T15:15:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "SOL 15m Momentum (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXSOL15M
risk:
  max_position: 12
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 10.0
loop:
  interval: 30
edge:
  sol:
    provider: coinbase
    symbol: SOL-USD
    fields: [change_5m, change_15m, price]
    refresh: 10s
rules:
  - name: upside_momentum
    when:
      all:
        - field: edge.sol.change_5m
          op: ">"
          value: 0.002
        - field: price
          op: ">"
          value: 0.20
        - field: price
          op: "<"
          value: 0.75
    action: buy_yes
    size: 4
  - name: downside_momentum
    when:
      all:
        - field: edge.sol.change_5m
          op: "<"
          value: -0.002
        - field: price
          op: ">"
          value: 0.25
        - field: price
          op: "<"
          value: 0.80
    action: buy_no
    size: 4
  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 2.5
        - field: price
          op: ">"
          value: 0.82
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.5
    action: sell_all
  - name: time_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/sol-15m-momentum-coinbase-edge-9b99b3c84c68
