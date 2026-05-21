# ETH High Prob

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/eth-high-prob-70c3f82f467d) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$3.02 |
| ROI on risk capital | 20.13% |
| Sharpe | 0.01 |
| Win rate | 100.00% |
| Max drawdown | $-0.06 |
| Trades | 13 |

Backtest window: `2026-04-08T00:59:00Z` to `2026-05-08T00:59:00Z`.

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
strategy_name: "ETH High Prob"
market:
  series_ticker: "KXETH15M"
risk:
  max_position: 15
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 8.0
loop:
  interval: 10
edge:
  eth:
    provider: coinbase
    symbol: ETH-USD
    fields:
      - ema_12_1m
      - sma_20_1m
      - change_5m
      - velocity_1m
    refresh: 10s
rules:
  - name: high_prob_long
    when:
      all:
        - field: edge.eth.ema_12_1m
          op: ">"
          value_field: edge.eth.sma_20_1m
        - field: edge.eth.change_5m
          op: ">"
          value: 0.008
        - field: price
          op: ">"
          value: 0.65
        - field: price
          op: "<"
          value: 0.88
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 5

  - name: high_prob_short
    when:
      all:
        - field: edge.eth.ema_12_1m
          op: "<"
          value_field: edge.eth.sma_20_1m
        - field: edge.eth.change_5m
          op: "<"
          value: -0.008
        - field: price
          op: ">"
          value: 0.65
        - field: price
          op: "<"
          value: 0.88
        - field: spread
          op: "<"
          value: 0.04
    action: buy_yes
    size: 5

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all

  - name: momentum_dead
    when:
      any:
        - field: edge.eth.velocity_1m
          op: "<"
          value: 0.0001
        - field: edge.eth.velocity_1m
          op: ">"
          value: -0.0001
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/eth-high-prob-70c3f82f467d
