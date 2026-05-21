# Custom on KXSOL15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxsol15m-a8df221eda04) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $0.00 |
| ROI on risk capital | 0.00% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $0.00 |
| Trades | 0 |

Backtest window: `2026-03-28T16:15:00Z` to `2026-04-25T16:15:00Z`.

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
  series_ticker: "KXSOL15M"
risk:
  max_position: 10
  price_floor: 0.10
  price_ceiling: 0.90
loop:
  interval: 10
edge:
  sol:
    provider: coinbase
    symbol: SOL-USD
    fields:
      - price
      - change_5m
      - ema_12_1m
      - sma_20_1m
    refresh: 10s
rules:
  - name: momentum_long
    when:
      all:
        - field: edge.sol.change_5m
          op: ">"
          value: 0.5
        - field: edge.sol.ema_12_1m
          op: ">"
          value_field: edge.sol.sma_20_1m
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: price
          op: "<"
          value: 0.85
    action: buy_yes
    size: 3

  - name: momentum_short
    when:
      all:
        - field: edge.sol.change_5m
          op: "<"
          value: -0.5
        - field: edge.sol.ema_12_1m
          op: "<"
          value_field: edge.sol.sma_20_1m
        - field: spread
          op: "<"
          value: 0.03
        - field: time_to_expiry
          op: ">"
          value: "5m"
        - field: price
          op: ">"
          value: 0.15
    action: buy_no
    size: 3

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all

  - name: momentum_faded
    when:
      any:
        - field: edge.sol.change_5m
          op: "<"
          value: -0.5
        - field: edge.sol.ema_12_1m
          op: "<"
          value_field: edge.sol.sma_20_1m
    action: sell_all

  - name: time_stop
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxsol15m-a8df221eda04
