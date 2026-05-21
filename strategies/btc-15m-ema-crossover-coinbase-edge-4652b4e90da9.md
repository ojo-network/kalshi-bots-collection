# BTC 15m EMA Crossover (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-15m-ema-crossover-coinbase-edge-4652b4e90da9) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$4.69 |
| ROI on risk capital | 31.27% |
| Sharpe | 0.05 |
| Win rate | 100.00% |
| Max drawdown | $-0.84 |
| Trades | 6 |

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
strategy_name: "BTC 15m EMA Crossover (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXBTC15M
risk:
  max_position: 15
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 12.0
loop:
  interval: 30
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [ema_12_1m, sma_20_1m, change_5m, price]
    refresh: 10s
rules:
  - name: ema_cross_long
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: ">"
          value: 0.002
        - field: price
          op: ">"
          value: 0.25
        - field: price
          op: "<"
          value: 0.60
    action: buy_yes
    size: 4
  - name: ema_cross_short
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: "<"
          value: -0.002
        - field: price
          op: ">"
          value: 0.40
        - field: price
          op: "<"
          value: 0.75
    action: buy_no
    size: 4
  - name: profit_exit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
        - field: price
          op: ">"
          value: 0.85
    action: sell_all
  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -4.0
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-15m-ema-crossover-coinbase-edge-4652b4e90da9
