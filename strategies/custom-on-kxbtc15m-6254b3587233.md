# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-6254b3587233) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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
    refresh: 5s
rules:
  - name: buy_yes_on_up_momentum
    when:
      all:
        - field: edge.btc.change_5m
          op: ">"
          value: 0.15
        - field: price
          op: "<"
          value: 0.60
        - field: time_to_expiry
          op: ">"
          value: "4m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: buy_no_on_down_momentum
    when:
      all:
        - field: edge.btc.change_5m
          op: "<"
          value: -0.15
        - field: price
          op: ">"
          value: 0.40
        - field: time_to_expiry
          op: ">"
          value: "4m"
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-6254b3587233
