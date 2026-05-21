# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-591eb0367780) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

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
  max_position: 5
  price_floor: 0.15
  price_ceiling: 0.85
  max_loss: 3.0
loop:
  interval: 10
edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields:
      - change_5m
      - ema_12_1m
      - sma_20_1m
    refresh: 5s
rules:
  - name: buy_yes_bullish_cross
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: ">"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: ">"
          value: 0.20
        - field: price
          op: "<"
          value: 0.50
        - field: time_to_expiry
          op: ">"
          value: "6m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 3

  - name: buy_no_bearish_cross
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: edge.btc.change_5m
          op: "<"
          value: -0.20
        - field: price
          op: ">"
          value: 0.50
        - field: time_to_expiry
          op: ">"
          value: "6m"
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 3

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 1.50
    action: sell_all

  - name: exit_signal_flip
    when:
      all:
        - field: edge.btc.ema_12_1m
          op: "<"
          value_field: edge.btc.sma_20_1m
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: exit_time
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
    action: sell_all

  - name: exit_stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -3.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-591eb0367780
