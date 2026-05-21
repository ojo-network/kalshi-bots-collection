# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-4ecb9ae83595) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$159.30 |
| ROI on risk capital | 15930.00% |
| Sharpe | 0.03 |
| Win rate | 94.62% |
| Max drawdown | $-0.34 |
| Trades | 1748 |

Backtest window: `2026-04-10T19:00:00Z` to `2026-05-10T19:00:00Z`.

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
  max_position: 1
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 0.50
loop:
  interval: 15

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields:
      - price
      - velocity_1m
    refresh: 5s

rules:
  - name: momentum_long
    when:
      all:
        - field: edge.btc.velocity_1m
          op: ">"
          value: 0.75
        - field: price
          op: "<="
          value: 0.25
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 1

  - name: momentum_short
    when:
      all:
        - field: edge.btc.velocity_1m
          op: "<"
          value: -0.75
        - field: price
          op: ">="
          value: 0.75
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 1

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 0.02
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_time
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "2m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -0.08
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-4ecb9ae83595
