# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-31cdd3d5c096) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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
  interval: 10

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields:
      - price
      - change_5m
    refresh: 5s

rules:
  - name: btc_rising
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: 0.50
        - field: price
          op: "<="
          value: 0.70
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 1

  - name: btc_falling
    when:
      all:
        - field: edge.btc.change_5m
          op: "<"
          value: -0.50
        - field: price
          op: ">="
          value: 0.30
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-31cdd3d5c096
