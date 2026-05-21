# BTC 1h Trend Confirmation (Coinbase Edge)

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-1h-trend-confirmation-coinbase-edge-01487ffb9851) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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

Backtest window: `2026-04-01T11:26:00Z` to `2026-05-01T11:26:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy_name: "BTC 1h Trend Confirmation (Coinbase Edge)"
strategy: custom
market:
  series_ticker: KXBTC
risk:
  max_position: 8
  price_floor: 0.20
  price_ceiling: 0.65
  max_loss: 6.0
loop:
  interval: 60
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [ema_12_1m, sma_20_1m, change_5m, change_15m, price]
    refresh: 20s
rules:
  - name: trend_long
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: ">"
          value: 0.005
        - field: edge.btc.change_15m
          op: ">"
          value: 0.008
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-1h-trend-confirmation-coinbase-edge-01487ffb9851
